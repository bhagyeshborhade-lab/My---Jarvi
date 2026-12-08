# My---Jarvi
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#061326">
<title>JARVIS Assistant</title>
<style>
:root{color-scheme:dark;--cyan:#66dcff;--blue:#168acb}
*{box-sizing:border-box}body{margin:0;min-height:100vh;background:radial-gradient(ellipse at 50% 35%,#12385b 0,#07182d 42%,#020711 100%);color:#e9f8ff;font-family:system-ui,Arial,sans-serif}
main{max-width:650px;margin:auto;padding:24px 18px 36px;display:flex;flex-direction:column;min-height:100vh}
header{display:flex;justify-content:space-between;align-items:center}
h1{letter-spacing:5px;color:var(--cyan);font-size:25px;margin:0;text-shadow:0 0 16px #168acb}
#status{font-size:11px;color:#8ddfff;letter-spacing:2px}
.core-wrap{display:grid;place-items:center;padding:34px 0 22px}
.core{width:190px;height:190px;border-radius:50%;display:grid;place-items:center;border:1px solid #45cfff;box-shadow:0 0 18px #168acb, inset 0 0 25px #168acb66;position:relative;background:radial-gradient(circle,#1d83b455,#061326 68%)}
.core:before,.core:after{content:"";position:absolute;border-radius:50%;inset:12px;border:2px dashed #58cfff88;animation:spin 18s linear infinite}
.core:after{inset:-10px;border:1px solid #2caee866;animation:spin 28s linear infinite reverse}
.core span{font-size:65px;color:#a9edff;text-shadow:0 0 20px #37caff}
.listening .core{animation:pulse 1.2s infinite}
@keyframes spin{to{transform:rotate(360deg)}}@keyframes pulse{50%{box-shadow:0 0 45px #25bfff,inset 0 0 35px #168acb}}
h2{font-size:12px;letter-spacing:2px;color:#7ddcff;margin:8px 0}
#chat{height:220px;overflow:auto;border:1px solid #28628a;border-radius:14px;background:#061426aa;padding:12px}
.msg{margin:0 0 12px;line-height:1.45;white-space:pre-wrap}.who{font-size:10px;color:#75dfff;letter-spacing:1px;font-weight:700}
.controls{display:flex;gap:8px;margin-top:12px}
input{min-width:0;flex:1;background:#071b30;border:1px solid #357da6;border-radius:10px;padding:13px;color:white;font-size:15px}
button{border:0;border-radius:10px;background:#087bb5;color:white;padding:12px 15px;font-weight:700}
button:active{transform:scale(.98)}.mic{width:100%;margin-top:10px;padding:15px;background:linear-gradient(90deg,#087bb5,#12558a)}
.small{font-size:11px;color:#9bb7c8;line-height:1.5;margin-top:12px}
a{color:#8ce4ff}
</style>
</head>
<body>
<main>
<header><h1>J.A.R.V.I.S</h1><div id="status">SYSTEM ONLINE</div></header>
<div class="core-wrap" id="coreWrap"><div class="core"><span>J</span></div></div>
<h2>ASSISTANT CONSOLE</h2>
<div id="chat" aria-live="polite">
<p class="msg"><span class="who">JARVIS</span><br>Good day. I am JARVIS. Tap the microphone and speak a command.</p>
</div>
<div class="controls">
<input id="prompt" placeholder="Type a message or command…" autocomplete="off">
<button id="send">SEND</button>
</div>
<button class="mic" id="mic">🎙 TAP TO TALK</button>
<p class="small">Try: “What time is it?”, “Open YouTube”, “Open Google”, or “Ask ChatGPT about space”. Voice recognition needs a supported browser and microphone permission. The voice is selected from voices installed on your tablet; a female English voice is preferred when available.</p>
<p class="small">This starter does not listen in the background. For privacy, the microphone starts only when you tap the button.</p>
</main>
<script>
const chat=document.getElementById('chat'), statusEl=document.getElementById('status'), coreWrap=document.getElementById('coreWrap');
function add(who,text){const p=document.createElement('p');p.className='msg';const s=document.createElement('span');s.className='who';s.textContent=who;p.append(s,document.createElement('br'),document.createTextNode(text));chat.append(p);chat.scrollTop=chat.scrollHeight}
let voices=[];
function loadVoices(){voices=speechSynthesis.getVoices()}
loadVoices();speechSynthesis.onvoiceschanged=loadVoices;
function speak(text){
  if(!('speechSynthesis' in window))return;
  const u=new SpeechSynthesisUtterance(text);u.lang='en-IN';
  const female=voices.find(v=>/^en/i.test(v.lang)&&/female|woman|zira|samantha|heera|priya/i.test(v.name));
  const english=voices.find(v=>/^en-IN/i.test(v.lang))||voices.find(v=>/^en/i.test(v.lang));
  if(female)u.voice=female;else if(english)u.voice=english;
  u.rate=0.96;u.pitch=1.08;
  u.onstart=()=>{statusEl.textContent='SPEAKING';coreWrap.classList.add('listening')};
  u.onend=()=>{statusEl.textContent='SYSTEM ONLINE';coreWrap.classList.remove('listening')};
  speechSynthesis.cancel();speechSynthesis.speak(u);
}
function respond(raw){
 const q=raw.trim();if(!q)return;
 add('YOU',q);
 const s=q.toLowerCase();let answer='';
 if(/\b(time|clock)\b/.test(s)){answer='The time is '+new Date().toLocaleTimeString([], {hour:'numeric',minute:'2-digit'})+'.'}
 else if(/\b(date|today)\b/.test(s)){answer='Today is '+new Date().toLocaleDateString('en-IN',{weekday:'long',year:'numeric',month:'long',day:'numeric'})+'.'}
 else if(s.includes('open youtube')){answer='Opening YouTube.';window.open('https://www.youtube.com','_blank')}
 else if(s.includes('open google')||s.includes('open browser')){answer='Opening Google.';window.open('https://www.google.com','_blank')}
 else if(s.includes('open maps')){answer='Opening Google Maps.';window.open('https://maps.google.com','_blank')}
 else if(s.startsWith('ask chatgpt')||s.startsWith('search for')||s.startsWith('explain')){
   const query=q.replace(/^(ask chatgpt|search for|explain)\s*/i,'');
   answer='I will open ChatGPT with your question. You can review and send it there.';
   window.open('https://chatgpt.com/?q='+encodeURIComponent(query),'_blank');
 } else if(s.includes('hello')||s.includes('hi jarvis')){answer='Hello. I am ready to help.'}
 else if(s.includes('your name')){answer='My name is JARVIS, your personal assistant.'}
 else {answer='I can tell you the time and date, open YouTube, Google or Maps, and send a question to ChatGPT. Try saying: Ask ChatGPT to explain artificial intelligence.'}
 add('JARVIS',answer);speak(answer);
}
document.getElementById('send').onclick=()=>{const el=document.getElementById('prompt');respond(el.value);el.value=''};
document.getElementById('prompt').addEventListener('keydown',e=>{if(e.key==='Enter')document.getElementById('send').click()});
const SpeechRecognition=window.SpeechRecognition||window.webkitSpeechRecognition;
document.getElementById('mic').onclick=()=>{
 if(!SpeechRecognition){add('JARVIS','Voice recognition is not available in this browser. Try the latest Chrome browser, or type your command.');speak('Voice recognition is not available. Please type your command.');return}
 const rec=new SpeechRecognition();rec.lang='en-IN';rec.interimResults=false;rec.maxAlternatives=1;
 rec.onstart=()=>{statusEl.textContent='LISTENING';coreWrap.classList.add('listening')};
 rec.onend=()=>{statusEl.textContent='SYSTEM ONLINE';coreWrap.classList.remove('listening')};
 rec.onerror=()=>{add('JARVIS','I could not hear that. Check microphone permission and try again.');};
 rec.onresult=e=>respond(e.results[0][0].transcript);
 try{rec.start()}catch(e){add('JARVIS','Please wait a moment and tap the microphone again.')}
};
</script>
</body>
</html>
