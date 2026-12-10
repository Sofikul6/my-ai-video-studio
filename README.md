# my-ai-video-studio
AI Bangla Voice and Automatic Video Maker

<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My AI Video Studio</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0d1424;color:#fff;font-family:Arial,sans-serif}
header{text-align:center;padding:24px 12px;background:#172744}
header h1{color:#53d8ff;margin:0 0 8px}
header p{color:#c5d5ed}
main{max-width:900px;margin:auto;padding:14px}
.card{background:#1a2941;padding:17px;margin:15px 0;border-radius:14px}
h2{font-size:19px;color:#58d9ff}
label{display:block;margin:12px 0 6px}
input,select,textarea{width:100%;padding:12px;border-radius:8px;background:#101c30;border:1px solid #536784;color:white}
textarea{height:150px}
button{padding:12px 16px;border:0;border-radius:8px;background:#087fca;color:white;font-weight:bold;margin:5px 3px}
button.green{background:#15945b}
button.red{background:#bd3d4a}
button:disabled{opacity:.5}
.small{font-size:13px;color:#bacbe0;line-height:1.7}
.scene{padding:12px;background:#293a55;border-radius:10px;margin:12px 0}
.scene img{width:100%;max-height:230px;object-fit:contain;margin-top:10px}
audio{width:100%;margin-top:10px}
canvas{width:100%;border-radius:10px;background:#000}
#status{color:#7df3ae;white-space:pre-wrap;line-height:1.6}
.download{display:inline-block;color:#64dcff;padding:12px}
</style>
</head>
<body>

<header>
<h1>🎬 My AI Video Studio</h1>
<p>আপনার গল্প, আপনার ভয়েস, আপনার ভিডিও</p>
</header>

<main>

<section class="card">
<h2>১. গল্প লিখুন</h2>
<textarea id="story" placeholder="আপনার সম্পূর্ণ গল্প এখানে লিখুন..."></textarea>
<label>ভিডিওর দৈর্ঘ্য</label>
<select id="duration">
<option value="8">৮ মিনিট</option>
<option value="10">১০ মিনিট</option>
<option value="20">২০ মিনিট</option>
<option value="30">৩০ মিনিট</option>
</select>
<button onclick="makeScenes()">গল্পের দৃশ্য তৈরি করুন</button>
<p class="small">গল্পের অনুচ্ছেদ অনুযায়ী দৃশ্য ভাগ করা হবে।</p>
</section>

<section class="card">
<h2>২. বাংলা AI ভয়েস</h2>
<label>কণ্ঠ নির্বাচন করুন</label>
<select id="gender">
<option value="female">বাংলা নারী কণ্ঠ</option>
<option value="male">বাংলা পুরুষ কণ্ঠ</option>
</select>
<label>ফোনে থাকা বাংলা কণ্ঠ</label>
<select id="voiceList"></select>
<button onclick="loadVoices()">কণ্ঠ খুঁজুন</button>
<button class="green" onclick="speakStory()">🔊 গল্প শুনুন</button>
<button class="red" onclick="stopVoice()">ভয়েস বন্ধ করুন</button>
<p class="small">এটি ফোনের Text-to-Speech কণ্ঠ ব্যবহার করে। নারী ও পুরুষ কণ্ঠের আলাদা পছন্দ ফোনে থাকা কণ্ঠের ওপর নির্ভর করবে।</p>
</section>

<section class="card">
<h2>৩. নিজের কণ্ঠ রেকর্ড করুন</h2>
<button class="red" onclick="startRecording()">🎙️ রেকর্ড শুরু</button>
<button onclick="stopRecording()">রেকর্ড বন্ধ</button>
<audio id="myAudio" controls></audio>
<button class="green" onclick="downloadVoice()">নিজের ভয়েস ডাউনলোড</button>
<p class="small">নিজের রেকর্ড করা ভয়েস ভিডিওর বর্ণনা হিসেবে ব্যবহার করা যাবে। এটি AI Voice Cloning নয়।</p>
</section>

<section class="card">
<h2>৪. গল্প অনুযায়ী ছবি যোগ করুন</h2>
<label>একসঙ্গে একাধিক ছবি নির্বাচন করুন</label>
<input type="file" id="images" accept="image/*" multiple>
<div id="scenes"></div>
</section>

<section class="card">
<h2>৫. ব্যাকগ্রাউন্ড মিউজিক</h2>
<label>মিউজিক নির্বাচন করুন</label>
<input type="file" id="music" accept="audio/*">
<label>গল্পের ভয়েস ফাইল</label>
<input type="file" id="narration" accept="audio/*">
<p class="small">নিজের রেকর্ড করা কণ্ঠ অথবা অন্য কোনো ভয়েস ফাইল ব্যবহার করতে পারবেন।</p>
</section>

<section class="card">
<h2>৬. ভিডিও তৈরি করুন</h2>
<canvas id="canvas" width="1280" height="720"></canvas>
<button class="green" id="createBtn" onclick="createVideo()">🎬 ভিডিও তৈরি করুন</button>
<p id="status">আপনার গল্প, ছবি ও অডিও যোগ করে শুরু করুন।</p>
<a id="videoLink" class="download" hidden download="my-ai-video.webm">⬇ ভিডিও ডাউনলোড করুন</a>
</section>

</main>

<script>
const $=id=>document.getElementById(id);

let voices=[];
let ownVoice=null;
let recorder=null;
let chunks=[];
let recording=false;
let sceneTexts=[];
let imageURLs=[];

function loadVoices(){
 if(!("speechSynthesis" in window))return;
 voices=speechSynthesis.getVoices();
 let list=$("voiceList");
 list.innerHTML="";
 let bn=voices.map((v,i)=>({v,i})).filter(x=>x.v.lang.toLowerCase().startsWith("bn"));
 bn.forEach(x=>{
  let op=document.createElement("option");
  op.value=x.i;
  op.textContent=x.v.name+" - "+x.v.lang;
  list.appendChild(op);
 });
 if(!bn.length){
  let op=document.createElement("option");
  op.textContent="বাংলা কণ্ঠ পাওয়া যায়নি";
  list.appendChild(op);
 }
}
if("speechSynthesis" in window){
 loadVoices();
 speechSynthesis.onvoiceschanged=loadVoices;
}

function speakStory(){
 let text=$("story").value.trim();
 if(!text)return alert("আগে গল্প লিখুন");
 loadVoices();
 let selected=voices[$("voiceList").value];
 if(!selected || !selected.lang.toLowerCase().startsWith("bn"))
  return alert("ফোনে বাংলা কণ্ঠ ইনস্টল করুন");
 let u=new SpeechSynthesisUtterance(text);
 u.voice=selected;
 u.lang=selected.lang;
 u.rate=.9;
 u.pitch=$("gender").value==="female"?1.1:.85;
 speechSynthesis.cancel();
 speechSynthesis.speak(u);
 $("status").textContent="কণ্ঠ চলছে: "+selected.name;
}
function stopVoice(){
 if("speechSynthesis" in window)speechSynthesis.cancel();
}

function makeScenes(){
 let text=$("story").value.trim();
 if(!text)return alert("আগে গল্প লিখুন");
 sceneTexts=text.split(/\n+/).map(s=>s.trim()).filter(Boolean);
 if(sceneTexts.length===1)
  sceneTexts=text.match(/[^।!?]+[।!?]?/g).map(s=>s.trim()).filter(Boolean);
 imageURLs=[];
 let box=$("scenes");
 box.innerHTML="";
 sceneTexts.forEach((s,i)=>{
  let d=document.createElement("div");
  d.className="scene";
  let title=document.createElement("b");
  title.textContent="দৃশ্য "+(i+1);
  let p=document.createElement("p");
  p.textContent=s;
  let inp=document.createElement("input");
  inp.type="file";
  inp.accept="image/*";
  inp.onchange=e=>{
   let f=e.target.files[0];
   if(!f)return;
   imageURLs[i]=URL.createObjectURL(f);
   showImage(d,imageURLs[i]);
  };
  d.append(title,p,inp);
  box.appendChild(d);
 });
 $("status").textContent=sceneTexts.length+"টি দৃশ্য তৈরি হয়েছে। প্রতিটি দৃশ্যে ছবি যোগ করুন।";
}
function showImage(box,url){
 let img=box.querySelector("img");
 if(!img){img=document.createElement("img");box.appendChild(img)}
 img.src=url;
}
$("images").onchange=e=>{
 let files=[...e.target.files];
 if(!sceneTexts.length)return alert("আগে গল্পের দৃশ্য তৈরি করুন");
 files.forEach((f,i)=>{
  if(i>=sceneTexts.length)return;
  imageURLs[i]=URL.createObjectURL(f);
  let d=$("scenes").children[i];
  if(d)showImage(d,imageURLs[i]);
 });
};

async function startRecording(){
 try{
  let stream=await navigator.mediaDevices.getUserMedia({audio:true});
  chunks=[];
  recorder=new MediaRecorder(stream);
  recorder.ondataavailable=e=>{if(e.data.size)chunks.push(e.data)};
  recorder.onstop=()=>{
   ownVoice=new Blob(chunks,{type:recorder.mimeType});
   $("myAudio").src=URL.createObjectURL(ownVoice);
   stream.getTracks().forEach(t=>t.stop());
   $("status").textContent="নিজের কণ্ঠ রেকর্ড হয়েছে।";
  };
  recorder.start();
  recording=true;
  $("status").textContent="রেকর্ড চলছে...";
 }catch(e){
  alert("মাইক্রোফোনের অনুমতি দিন। HTTPS সাইট ব্যবহার করুন।");
 }
}
function stopRecording(){
 if(recorder&&recording){
  recorder.stop();
  recording=false;
 }
}
function downloadBlob(blob,name){
 let url=URL.createObjectURL(blob);
 let a=document.createElement("a");
 a.href=url;
 a.download=name;
 a.click();
 setTimeout(()=>URL.revokeObjectURL(url),5000);
}
function downloadVoice(){
 if(!ownVoice)return alert("আগে কণ্ঠ রেকর্ড করুন");
 downloadBlob(ownVoice,"my-bangla-voice.webm");
}

function drawText(ctx,index){
 let w=1280,h=720;
 ctx.fillStyle="rgba(0,0,0,.68)";
 ctx.fillRect(0,475,w,245);
 ctx.fillStyle="white";
 ctx.textAlign="center";
 ctx.font="bold 36px sans-serif";
 let words=(sceneTexts[index]||"").split(/\s+/);
 let line="",y=550;
 for(let word of words){
  let test=line?line+" "+word:word;
  if(ctx.measureText(test).width>1120){
   ctx.fillText(line,640,y);
   line=word;y+=48;
  }else line=test;
  if(y>690)break;
 }
 if(line)ctx.fillText(line,640,y);
}
async function drawScene(index){
 let canvas=$("canvas"),ctx=canvas.getContext("2d");
 ctx.fillStyle="#15233b";
 ctx.fillRect(0,0,1280,720);
 let url=imageURLs[index];
 if(url){
  try{
   let img=new Image();
   img.src=url;
   await new Promise((resolve,reject)=>{
    img.onload=resolve;
    img.onerror=reject;
   });
   let scale=Math.max(1280/img.width,720/img.height);
   let sw=1280/scale,sh=720/scale;
   ctx.drawImage(img,(img.width-sw)/2,(img.height-sh)/2,sw,sh,0,0,1280,720);
  }catch(e){}
 }
 drawText(ctx,index);
}
async function createVideo(){
 if(!sceneTexts.length)makeScenes();
 if(!sceneTexts.length)return;
 let btn=$("createBtn");
 btn.disabled=true;
 try{
  let canvas=$("canvas");
  let stream=canvas.captureStream(25);
  let audioCtx=new(window.AudioContext||window.webkitAudioContext)();
  let dest=audioCtx.createMediaStreamDestination();
  let narr=$("narration").files[0]||ownVoice;
  let musicFile=$("music").files[0];
  let narrationAudio=null,musicAudio=null;
  let duration=Number($("duration").value)*60;
  let sceneDuration=duration/sceneTexts.length;
  if(narr){
   narrationAudio=new Audio(URL.createObjectURL(narr));
   narrationAudio.preload="auto";
   await new Promise(resolve=>{
    narrationAudio.onloadedmetadata=resolve;
    narrationAudio.onerror=resolve;
    narrationAudio.load();
    setTimeout(resolve,5000);
   });
   if(Number.isFinite(narrationAudio.duration)&&narrationAudio.duration>0)
    duration=Math.max(duration,narrationAudio.duration);
   let source=audioCtx.createMediaElementSource(narrationAudio);
   source.connect(dest);
  }
  if(musicFile){
   musicAudio=new Audio(URL.createObjectURL(musicFile));
   musicAudio.loop=true;
   let source=audioCtx.createMediaElementSource(musicAudio);
   let gain=audioCtx.createGain();
   gain.gain.value=.15;
   source.connect(gain).connect(dest);
  }
  dest.stream.getAudioTracks().forEach(t=>stream.addTrack(t));
  let mime=MediaRecorder.isTypeSupported("video/webm;codecs=vp9,opus")
   ?"video/webm;codecs=vp9,opus":"video/webm";
  let rec=new MediaRecorder(stream,{mimeType:mime});
  let parts=[];
  rec.ondataavailable=e=>{if(e.data.size)parts.push(e.data)};
  let finished=new Promise(resolve=>rec.onstop=resolve);
  await audioCtx.resume();
  await drawScene(0);
  rec.start(1000);
  if(narrationAudio)narrationAudio.play().catch(()=>{});
  if(musicAudio)musicAudio.play().catch(()=>{});
  $("status").textContent="ভিডিও তৈরি হচ্ছে। অনুগ্রহ করে অপেক্ষা করুন...";
  let start=performance.now(),last=0;
  await new Promise(resolve=>{
   async function frame(now){
    let elapsed=(now-start)/1000;
    let index=Math.min(sceneTexts.length-1,Math.floor(elapsed/sceneDuration));
    if(index!==last){
     last=index;
     await drawScene(index);
    }
    if(elapsed>=duration){resolve();return}
    requestAnimationFrame(frame);
   }
   requestAnimationFrame(frame);
  });
  rec.stop();
  await finished;
  if(narrationAudio)narrationAudio.pause();
  if(musicAudio)musicAudio.pause();
  stream.getTracks().forEach(t=>t.stop());
  await audioCtx.close();
  let blob=new Blob(parts,{type:"video/webm"});
  let url=URL.createObjectURL(blob);
  $("videoLink").href=url;
  $("videoLink").hidden=false;
  $("status").textContent="ভিডিও তৈরি হয়েছে। ডাউনলোড লিংকে চাপ দিন।";
 }catch(e){
  $("status").textContent="সমস্যা: "+e.message;
 }finally{
  btn.disabled=false;
 }
}
</script>
</body>
</html>
