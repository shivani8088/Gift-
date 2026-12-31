<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#ffd8eb">
<title>Bestie World 2027 💗</title>
<style>
:root{--pink:#ff75ad;--deep:#a83d78;--lav:#c9b7ff;--ink:#603653;--cream:#fff9fc}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;font-family:"Trebuchet MS",system-ui,sans-serif;color:var(--ink);background:linear-gradient(135deg,#ffe2ef,#eee5ff 55%,#dff7ff);overflow-x:hidden}
button,input{font:inherit}
button{border:0;border-radius:999px;padding:13px 21px;background:linear-gradient(135deg,#ff75ad,#b99aff);color:white;font-weight:800;cursor:pointer;box-shadow:0 7px 18px #b65b9b33;transition:transform .18s}
button:hover{transform:translateY(-2px)}button:active{transform:scale(.97)}
button.secondary{background:#fff;color:var(--deep);border:2px solid #f4c4dc}
button:disabled{opacity:.45;cursor:not-allowed;transform:none}
.shell{width:min(760px,94vw);margin:22px auto 50px;position:relative;z-index:1}
.top{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:12px}
.brand{font-weight:1000;color:var(--deep);letter-spacing:.4px}
.music{padding:9px 14px;font-size:.9rem}
.progress{height:8px;background:#ffffffa8;border-radius:20px;overflow:hidden;margin-bottom:16px}
#bar{height:100%;width:11.11%;background:linear-gradient(90deg,#ff79b3,#a78bfa);transition:width .35s}
.page{display:none;background:#ffffffdf;backdrop-filter:blur(8px);border:1px solid #fff;border-radius:28px;padding:clamp(20px,5vw,38px);box-shadow:0 18px 55px #89517b20;min-height:480px;animation:pop .35s ease}
.page.active{display:flex;flex-direction:column;align-items:center;text-align:center}
@keyframes pop{from{opacity:0;transform:translateY(10px) scale(.985)}to{opacity:1;transform:none}}
h1{font-size:clamp(2rem,7vw,3.2rem);line-height:1.08;margin:8px 0 12px;color:var(--deep)}
h2{font-size:clamp(1.5rem,5vw,2rem);color:var(--deep);margin:5px 0 12px}
p{line-height:1.65;font-size:1.03rem;margin:8px 0 16px}
.emoji{font-size:clamp(3rem,12vw,5rem);margin:4px 0 8px;filter:drop-shadow(0 5px 5px #c77aa533)}
.tag{display:inline-block;background:#ffe5f1;color:#a33f78;padding:7px 13px;border-radius:99px;font-weight:800;font-size:.83rem;margin:5px}
.card{background:#fff6fb;border:1px dashed #eeb1d0;border-radius:18px;padding:16px;width:100%;margin:8px 0;text-align:left}
.actions{display:flex;justify-content:center;gap:10px;flex-wrap:wrap;margin-top:auto;padding-top:22px;width:100%}
input[type=password],input[type=text]{width:min(320px,100%);padding:14px 16px;border:2px solid #efc4dc;border-radius:14px;outline:none;text-align:center;background:white;color:var(--ink);margin:8px}
input:focus{border-color:#b18ae8}
.choice{display:block;width:100%;text-align:left;margin:8px 0;padding:13px 16px;border-radius:15px;background:#fff;color:var(--deep);border:2px solid #f4d3e4;box-shadow:none}
.choice.selected{background:#ffe7f2;border-color:#d77ab0}
.feedback{min-height:28px;font-weight:800;color:#9d4c80;margin:8px}
.list{padding-left:22px;text-align:left;line-height:1.8}
.letter{font-family:Georgia,serif;font-size:1.08rem;line-height:1.9;background:#fff8fc;border-left:4px solid #f39ac4;padding:18px;border-radius:12px;text-align:left}
.certificate{width:100%;padding:24px 16px;border:7px double #e8a4c7;border-radius:18px;background:linear-gradient(135deg,#fff8fc,#f2edff);position:relative}
.certificate h2{font-family:Georgia,serif}
.seal{display:inline-grid;place-items:center;width:74px;height:74px;border-radius:50%;background:#f7d6e8;color:#a83d78;font-size:2rem;border:3px solid white;box-shadow:0 0 0 2px #d98db6;margin:12px}
.small{font-size:.85rem;opacity:.8}
.float{position:fixed;z-index:0;pointer-events:none;animation:floatUp linear infinite;opacity:.6}
@keyframes floatUp{from{transform:translateY(105vh) rotate(0)}to{transform:translateY(-15vh) rotate(300deg)}}
.confetti{position:fixed;z-index:5;top:-15px;width:9px;height:14px;animation:fall 2.8s linear forwards;pointer-events:none}
@keyframes fall{to{transform:translateY(110vh) rotate(720deg);opacity:.2}}
footer{text-align:center;font-size:.8rem;padding:14px;color:#855879}
@media(max-width:480px){.page{min-height:520px;border-radius:22px}.actions button{flex:1;min-width:125px}.top{align-items:flex-start}.brand{font-size:.9rem}}
</style>
</head>
<body>
<div class="shell">
  <div class="top"><div class="brand">🌈 BESTIE WORLD 2027</div><button class="music secondary" id="musicBtn" onclick="toggleMusic()">🎵 Music: OFF</button></div>
  <div class="progress"><div id="bar"></div></div>

  <!-- PAGE 1 -->
  <section class="page active" id="p1">
    <div class="emoji">🧸💗</div><span class="tag">A tiny universe made just for you</span>
    <h1>Welcome to<br>Bestie World!</h1>
    <p>Helloooo, meri favourite headache! 😂<br>Ek chhota sa New Year surprise tumhara wait kar raha hai.</p>
    <div class="card" style="text-align:center"><b>🔐 Secret entry pass</b><br><span class="small">Hint: four magical digits 😉</span><br><input id="pass" type="password" inputmode="numeric" maxlength="4" placeholder="Enter password"><div class="feedback" id="passMsg"></div><button onclick="unlock()">Unlock my surprise ✨</button></div>
    <p class="small">Turn on the music for extra cute vibes 🎶</p>
  </section>

  <!-- PAGE 2 -->
  <section class="page" id="p2">
    <div class="emoji">🚨🕵️‍♀️</div><h1>Mission 2027 Started!</h1>
    <p>Agent Bestie, tum select ho chuki ho for the most important mission of the year.</p>
    <div class="card"><b>MISSION OBJECTIVES</b><ul class="list"><li>Smile at least 100 times 😁</li><li>Keep our friendship full of madness 🤪</li><li>Collect more memories in 2027 📸</li><li>Never forget that you're special 💗</li></ul></div>
    <p>Ready ho? Mission se bhaagna allowed nahi hai! 😂</p>
    <div class="actions"><button onclick="go(3)">Accept Mission 🚀</button></div>
  </section>

  <!-- PAGE 3 -->
  <section class="page" id="p3">
    <div class="emoji">🔐🧩</div><h2>Solve a Friendship Riddle</h2>
    <p>What gets bigger when two besties share it, but never gets used up?</p>
    <button class="choice" onclick="riddle(false,this)">A. Their phone battery 🔋</button>
    <button class="choice" onclick="riddle(true,this)">B. Memories and laughter 💗</button>
    <button class="choice" onclick="riddle(false,this)">C. Their homework pile 📚</button>
    <div class="feedback" id="riddleMsg">Choose wisely, detective! 🧐</div>
    <div class="actions"><button id="riddleNext" disabled onclick="go(4)">Next page ➜</button></div>
  </section>

  <!-- PAGE 4 -->
  <section class="page" id="p4">
    <div class="emoji">🤣🍿</div><h2>Funny Questions About Me</h2>
    <p>Let's see how well you know your favourite human. 😂</p>
    <div class="card"><b>1. If I say “I'm not angry”, what does it mean?</b>
      <button class="choice" onclick="funny(this,'Correct! You know the warning signs. 😂')">A. Everything is totally normal 😇</button>
      <button class="choice" onclick="funny(this,'Hmm… suspicious answer! Try again. 🤨')">B. I need 5 minutes and snacks 🍫</button>
      <button class="choice" onclick="funny(this,'Correct! You know the warning signs. 😂')">C. Drama loading… 99% 🎭</button>
    </div>
    <div class="card"><b>2. My biggest talent is probably…</b>
      <button class="choice" onclick="funny(this,'Correct! Professional bakbak champion. 🏆')">A. Talking non-stop 🗣️</button>
      <button class="choice" onclick="funny(this,'Nice try, but bakbak wins! 😂')">B. Staying quiet for 24 hours 🤐</button>
      <button class="choice" onclick="funny(this,'Correct! Professional bakbak champion. 🏆')">C. Making random plans 🤪</button>
    </div>
    <div class="feedback" id="funnyMsg">Pick an answer and see what happens!</div>
    <div class="actions"><button onclick="go(5)">Next page ➜</button></div>
  </section>

  <!-- PAGE 5 -->
  <section class="page" id="p5">
    <div class="emoji">😂💅</div><h2>10 Reasons You're My Most Irritating Bestie</h2>
    <p>Complaints department is officially open. 🤣</p>
    <div class="card"><ol class="list">
      <li>You disturb my peace… professionally. 😂</li>
      <li>Your bakbak has unlimited data. 📶</li>
      <li>You make me laugh at the wrong time. 🤭</li>
      <li>You know too many of my secrets. 🤫</li>
      <li>You can turn a tiny thing into a full movie. 🎬</li>
      <li>Your “one minute” means who-knows-how-long. ⏰</li>
      <li>You are impossible to ignore. 😭</li>
      <li>You make silly things feel memorable. 💗</li>
      <li>You are my favourite notification. 📱</li>
      <li>Worst of all… I wouldn't replace you. 🥹</li>
    </ol></div>
    <div class="actions"><button onclick="go(6)">Awww, next ➜</button></div>
  </section>

  <!-- PAGE 6 -->
  <section class="page" id="p6">
    <div class="emoji">💌🌷</div><h2>A Secret Letter For You</h2>
    <div class="letter">
      Dear Bestie,<br><br>
      Kabhi-kabhi distance ki wajah se lagta hai ki we should have more moments together. But honestly, kilometres can't measure a real friendship. Even from far away, you can make an ordinary day feel special.<br><br>
      Thank you for every laugh, every silly conversation, and every little moment. I hope 2027 brings you happiness, confidence, new opportunities and countless reasons to smile.<br><br>
      Please never forget: you matter, and our friendship is one of my favourite parts of life.<br><br>
      Lots of love and unlimited pagalpan,<br><b>Your forever partner-in-crime 💗</b>
    </div>
    <div class="actions"><button onclick="go(7)">Keep reading ➜</button></div>
  </section>

  <!-- PAGE 7 -->
  <section class="page" id="p7">
    <div class="emoji">🎮🎀</div><h2>Funny Friendship Quiz</h2>
    <p>Choose your bestie superpower!</p>
    <div class="card"><b>1. Our friendship should have an official rule:</b>
      <button class="choice" onclick="quiz(this,'Rule accepted: snacks are friendship currency. 🍟')">A. Never say no to snacks 🍟</button>
      <button class="choice" onclick="quiz(this,'Correct energy: laugh first, ask later. 🤣')">B. Laugh first, understand later 🤣</button>
      <button class="choice" onclick="quiz(this,'Both are valid bestie laws! 💗')">C. Both, obviously! 💗</button>
    </div>
    <div class="card"><b>2. If we meet after a long time, first thing?</b>
      <button class="choice" onclick="quiz(this,'A full-volume reunion! 📢')">A. A giant hello and 100 stories 🗣️</button>
      <button class="choice" onclick="quiz(this,'Photo evidence is compulsory. 📸')">B. Take 500 photos 📸</button>
      <button class="choice" onclick="quiz(this,'All of the above. No debate. 😂')">C. All of the above 😂</button>
    </div>
    <div class="feedback" id="quizMsg">There are no wrong answers in bestie madness! 😎</div>
    <div class="actions"><button onclick="go(8)">Next page ➜</button></div>
  </section>

  <!-- PAGE 8 -->
  <section class="page" id="p8">
    <div class="emoji">🥹🌙</div><h2>Things I Want To Say But Never Say</h2>
    <div class="card"><ul class="list">
      <li>I genuinely appreciate having you in my life.</li>
      <li>Even when we don't talk every day, I still care.</li>
      <li>I hope you never doubt how valuable you are.</li>
      <li>I want to see you achieve all the things you dream about.</li>
      <li>Thank you for being part of my story. 💗</li>
    </ul></div>
    <p>Distance is just a number; friendship is the real connection. 🫶</p>
    <div class="actions"><button onclick="go(9)">One last surprise… 🎁</button></div>
  </section>

  <!-- PAGE 9 -->
  <section class="page" id="p9">
    <div class="emoji">🎆🎁💗</div><span class="tag">Mission completed, Bestie!</span>
    <h1>Happy New Year 2027!</h1>
    <p>May your year be full of happiness, courage, beautiful surprises and dreams coming true. New year, new memories, same crazy friendship! 🥳</p>
    <div class="certificate" id="cert">
      <div class="seal">🏆</div>
      <span class="tag">OFFICIAL & VERY IMPORTANT</span>
      <h2>Best Friends Forever</h2>
      <p>This certificate is proudly awarded to</p>
      <h2 id="friendName">MY AMAZING BESTIE</h2>
      <p>For outstanding achievements in making life funnier, brighter and more memorable.</p>
      <p><b>Title:</b> Chief Happiness Officer & Professional Irritation Expert 😂</p>
      <p><b>Valid:</b> 2027 and beyond ♾️</p>
      <p class="small">Signed with love by your partner-in-crime 💗</p>
    </div>
    <p>You're not just a friend; you're a whole happy chapter. 🥹</p>
    <div class="actions"><button onclick="celebrate()">Celebrate! 🎉</button><button class="secondary" onclick="window.print()">Save certificate 🖨️</button></div>
    <p class="small">Take a screenshot or use Print → Save as PDF to keep the certificate.</p>
  </section>
  <footer>Made with 💗, laughter & a little bit of pagalpan.</footer>
</div>
<script>
let current=1, audioCtx=null, musicOn=false, musicTimer=null, note=0;
const melody=[523.25,659.25,783.99,659.25,587.33,698.46,880,698.46,523.25,659.25,783.99,1046.5];
function go(n){document.getElementById('p'+current).classList.remove('active');current=n;document.getElementById('p'+current).classList.add('active');document.getElementById('bar').style.width=(current/9*100)+'%';window.scrollTo({top:0,behavior:'smooth'});if(n===9)confetti(55)}
function unlock(){let v=document.getElementById('pass').value;if(v==='1234'){document.getElementById('passMsg').textContent='Access granted! Welcome, Agent Bestie. 💗';go(2)}else{document.getElementById('passMsg').textContent='Wrong password! Hint: four digits 😉'}}
function riddle(ok,el){document.querySelectorAll('#p3 .choice').forEach(b=>b.classList.remove('selected'));el.classList.add('selected');document.getElementById('riddleMsg').textContent=ok?'Correct! Memories and laughter keep growing. 🥹':'Not quite! Try another answer. 😄';document.getElementById('riddleNext').disabled=!ok}
function funny(el,msg){el.parentElement.querySelectorAll('.choice').forEach(b=>b.classList.remove('selected'));el.classList.add('selected');document.getElementById('funnyMsg').textContent=msg}
function quiz(el,msg){el.parentElement.querySelectorAll('.choice').forEach(b=>b.classList.remove('selected'));el.classList.add('selected');document.getElementById('quizMsg').textContent=msg}
function toggleMusic(){if(musicOn){stopMusic();return}startMusic()}
function startMusic(){try{audioCtx=audioCtx||new(window.AudioContext||window.webkitAudioContext)();audioCtx.resume();musicOn=true;document.getElementById('musicBtn').textContent='🎵 Music: ON';playNote();musicTimer=setInterval(playNote,360)}catch(e){document.getElementById('musicBtn').textContent='Music unavailable'}}
function playNote(){if(!musicOn||!audioCtx)return;let osc=audioCtx.createOscillator(),gain=audioCtx.createGain();osc.type='sine';osc.frequency.value=melody[note++%melody.length];gain.gain.setValueAtTime(.0001,audioCtx.currentTime);gain.gain.exponentialRampToValueAtTime(.055,audioCtx.currentTime+.03);gain.gain.exponentialRampToValueAtTime(.0001,audioCtx.currentTime+.29);osc.connect(gain);gain.connect(audioCtx.destination);osc.start();osc.stop(audioCtx.currentTime+.3)}
function stopMusic(){musicOn=false;clearInterval(musicTimer);document.getElementById('musicBtn').textContent='🎵 Music: OFF'}
function confetti(count){for(let i=0;i<count;i++){let e=document.createElement('i');e.className='confetti';e.style.left=Math.random()*100+'vw';e.style.background=['#ff72aa','#b79aff','#ffd166','#75d9d0'][i%4];e.style.animationDelay=Math.random()*.7+'s';document.body.appendChild(e);setTimeout(()=>e.remove(),3500)}}
for(let i=0;i<14;i++){let e=document.createElement('div');e.className='float';e.textContent=['💗','✨','⭐','🌸'][i%4];e.style.left=Math.random()*100+'vw';e.style.animationDuration=(12+Math.random()*15)+'s';e.style.animationDelay=(-Math.random()*20)+'s';e.style.fontSize=(13+Math.random()*17)+'px';document.body.appendChild(e)}
</script>
</body>
</html>
