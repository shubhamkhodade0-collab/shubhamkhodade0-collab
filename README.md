 <div align="center">

# 👋 Hey, I'm Shubham Khodade

### 🎓 Student Developer | 💻 Programmer | 🚀 Tech Enthusiast

*Learning, building, and growing one line of code at a time.*

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shubhamkhodade0-collab)

</div>

---

## 💫 About Me

- 🎓 I'm a Student Developer passionate about programming.
- 💻 Currently working with **C++ and Java**.
- 🧠 Learning Data Structures and Algorithms (DSA).
- 🚀 Interested in problem-solving and software development.
- 🌱 Always exploring new technologies and improving my skills.

---

## 🛠️ Tech Stack

<div align="center">

### Languages & Programming

<img src="https://skillicons.dev/icons?i=cpp,java&theme=dark" />

### Core Concepts

![DSA](https://img.shields.io/badge/Data_Structures_&_Algorithms-8B5CF6?style=for-the-badge)
![Problem Solving](https://img.shields.io/badge/Problem_Solving-6366F1?style=for-the-badge)

</div>

---

## 🎯 Current Goals

- 📚 Strengthen my DSA fundamentals.
- 💡 Improve problem-solving skills.
- ☕ Become more proficient in Java.
- ⚡ Build interesting programming projects.
- 🚀 Grow as a software developer.

---

## 🤝 Connect With Me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Follow_Me-181717?style=for-the-badge&logo=github)](https://github.com/shubhamkhodade0-collab)
<br>
📧 : shubhamkhodade0@gmail.com
</div>

---

<div align="center">

### 💜 Thanks for visiting my profile!

*Keep Learning. Keep Building. Keep Growing.*

![Profile Views](https://komarev.com/ghpvc/?username=shubhamkhodade0-collab&color=8B5CF6&style=flat-square&label=PROFILE+VIEWS)

</div>

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title></title>
<style>
*{box-sizing:border-box}body{margin:0;min-height:100vh;min-height:100dvh;display:grid;place-items:center;padding:14px;background:radial-gradient(circle at top,#26366a,#090d1b 65%);color:#f5f7ff;font-family:system-ui,Segoe UI,sans-serif}
.game{width:min(520px,100%)}header{text-align:center;margin-bottom:12px}h1{margin:0;font-size:clamp(2rem,8vw,3rem);letter-spacing:-.06em}h1 span{color:#5de7ff}.sub{margin:3px 0;color:#b8c3e5}
.stats{display:flex;justify-content:space-between;gap:8px;margin:10px 0}.stat{flex:1;text-align:center;background:#ffffff12;border:1px solid #ffffff20;border-radius:13px;padding:8px}.stat small{display:block;color:#aeb9dd;text-transform:uppercase;font-size:.7rem;letter-spacing:.1em}.stat b{font-size:1.25rem;font-variant-numeric:tabular-nums}
.frame{position:relative;border:2px solid #6479ad;border-radius:18px;overflow:hidden;box-shadow:0 20px 50px #0008;background:#18223c}
canvas{display:block;width:100%;height:auto;max-height:clamp(120px,calc(100vh - 150px),620px);max-height:clamp(120px,calc(100dvh - 150px),620px);touch-action:none}
.overlay{position:absolute;inset:0;background:#080d1bcc;display:grid;place-items:center;text-align:center;padding:22px}.panel{max-width:340px}.panel h2{font-size:1.8rem;margin:0 0 8px}.panel p{color:#c2cbe5;line-height:1.5;margin:0 0 17px}
button{border:0;border-radius:999px;padding:12px 23px;background:linear-gradient(100deg,#16cde7,#6475ff);color:#061126;font-weight:900;font-size:1rem;cursor:pointer}
</style>
</head>
<body>
<main class="game">
<header><h1>🏎️<span></span></h1><p class="sub">Dodge traffic. Collect coins. Beat your high score!</p></header>
<div class="stats"><div class="stat"><small>Score</small><b id="score">0</b></div><div class="stat"><small>Coins</small><b id="coins">0</b></div><div class="stat"><small>Best</small><b id="best">0</b></div></div>
<div class="frame">
<canvas id="game" width="420" height="620" aria-label="Car racing game"></canvas>
<div class="overlay" id="overlay"><div class="panel"><h2 id="title">Ready to race? 🏁</h2><p id="message">Steer left and right to dodge traffic. Collect golden coins and survive as long as you can!</p><button id="start">Start race</button></div></div>
</div>
</main>
<script>
(()=>{
const canvas=document.querySelector('#game'),ctx=canvas.getContext('2d');
const $=s=>document.querySelector(s),overlay=$('#overlay');
let car={lane:1,x:210,y:510},traffic=[],coins=[],score=0,coinCount=0,best=Number(localStorage.getItem('neonRacerBest')||0);
let running=false,last=0,spawn=0,coinSpawn=0,speed=245,roadOffset=0,held={};
$('#best').textContent=best;
const laneX=[105,210,315];
function reset(){car.lane=1;car.x=laneX[1];traffic=[];coins=[];score=0;coinCount=0;speed=245;spawn=0;coinSpawn=0;roadOffset=0;updateHud();}
function updateHud(){$('#score').textContent=Math.floor(score);$('#coins').textContent=coinCount;}
function roundedRect(x,y,w,h,r,color){ctx.fillStyle=color;ctx.beginPath();ctx.roundRect(x,y,w,h,r);ctx.fill();}
function drawCar(x,y,color,player=false){
  ctx.save();ctx.translate(x,y);
  // wheels
  roundedRect(-24,-27,9,23,4,'#090d16');roundedRect(15,-27,9,23,4,'#090d16');
  roundedRect(-24,8,9,23,4,'#090d16');roundedRect(15,8,9,23,4,'#090d16');
  roundedRect(-17,-34,34,68,9,color);
  roundedRect(-12,-22,24,20,5,player?'#a8f5ff':'#dceaff');
  roundedRect(-12,5,24,14,4,player?'#087e9d':'#33415d');
  ctx.fillStyle='#fff4a8';ctx.fillRect(-13,-32,7,4);ctx.fillRect(6,-32,7,4);
  ctx.fillStyle='#ff596b';ctx.fillRect(-13,28,7,4);ctx.fillRect(6,28,7,4);
  ctx.restore();
}
function draw(){
  ctx.clearRect(0,0,420,620);
  ctx.fillStyle='#183e36';ctx.fillRect(0,0,420,620);
  ctx.fillStyle='#30394c';ctx.fillRect(48,0,324,620);
  ctx.fillStyle='#f1d87c';ctx.fillRect(48,0,5,620);ctx.fillRect(367,0,5,620);
  ctx.strokeStyle='#dce5f4';ctx.lineWidth=4;ctx.setLineDash([28,24]);
  ctx.lineDashOffset=-roadOffset;ctx.beginPath();ctx.moveTo(156,0);ctx.lineTo(156,620);ctx.moveTo(264,0);ctx.lineTo(264,620);ctx.stroke();ctx.setLineDash([]);
  // roadside scenery
  for(let i=0;i<9;i++){let y=((i*90+roadOffset*1.4)%700)-60;ctx.fillStyle=i%2?'#4f9a62':'#397b59';ctx.beginPath();ctx.arc(20,y,10,0,Math.PI*2);ctx.arc(400,y+35,12,0,Math.PI*2);ctx.fill();}
  coins.forEach(c=>{ctx.beginPath();ctx.fillStyle='#ffd84d';ctx.arc(c.x,c.y,10,0,Math.PI*2);ctx.fill();ctx.strokeStyle='#fff2a6';ctx.lineWidth=3;ctx.stroke();ctx.fillStyle='#986314';ctx.font='bold 12px sans-serif';ctx.textAlign='center';ctx.fillText('$',c.x,c.y+4);});
  traffic.forEach(t=>drawCar(t.x,t.y,t.color));
  drawCar(car.x,car.y,'#13c9e8',true);
  ctx.fillStyle='#ffffffaa';ctx.font='bold 12px system-ui';ctx.textAlign='left';ctx.fillText('',64,24);
}
function move(dir){if(!running)return;car.lane=Math.max(0,Math.min(2,car.lane+dir));}
function hit(a,b){return Math.abs(a.x-b.x)<36&&Math.abs(a.y-b.y)<53;}
function end(){running=false;best=Math.max(best,Math.floor(score));localStorage.setItem('neonRacerBest',best);$('#best').textContent=best;$('#title').textContent='Race over! 🏁';$('#message').textContent=`You scored ${Math.floor(score)} points and collected ${coinCount} coins. Can you beat your best of ${best}?`;$('#start').textContent='Race again';overlay.style.display='grid';}
function frame(ts){
 if(!running)return;let dt=Math.min((ts-last)/1000,.035);last=ts;score+=dt*10;speed=Math.min(430,245+score*1.25);roadOffset=(roadOffset+speed*dt)%52;
 spawn-=dt;coinSpawn-=dt;
 if(spawn<=0){let lane=Math.floor(Math.random()*3);traffic.push({x:laneX[lane],y:-55,color:['#f05b76','#a78bfa','#f59e42','#72d572'][Math.floor(Math.random()*4)]});spawn=Math.max(.48,1.05-score/500);}
 if(coinSpawn<=0){coins.push({x:laneX[Math.floor(Math.random()*3)],y:-20});coinSpawn=1.25+Math.random()*.7;}
 traffic.forEach(t=>t.y+=speed*dt);coins.forEach(c=>c.y+=speed*dt);
 traffic=traffic.filter(t=>t.y<680);coins=coins.filter(c=>c.y<660);
 car.x+=(laneX[car.lane]-car.x)*Math.min(1,dt*13);
 for(const t of traffic){if(hit(car,t)){draw();end();return;}}
 coins=coins.filter(c=>{if(hit(car,c)){coinCount++;score+=25;return false;}return true;});
 updateHud();draw();requestAnimationFrame(frame);
}
function start(){reset();running=true;overlay.style.display='none';last=performance.now();requestAnimationFrame(frame);}
$('#start').addEventListener('click',start);
window.addEventListener('keydown',e=>{if(['ArrowLeft','ArrowRight','a','d','A','D'].includes(e.key))e.preventDefault();if(e.repeat)return;if(e.key==='ArrowLeft'||e.key.toLowerCase()==='a')move(-1);if(e.key==='ArrowRight'||e.key.toLowerCase()==='d')move(1);});
let touchX=null;
canvas.addEventListener('touchstart',e=>{touchX=e.touches[0].clientX;},{passive:true});
canvas.addEventListener('touchend',e=>{if(touchX===null)return;let dx=e.changedTouches[0].clientX-touchX;if(Math.abs(dx)>20)move(dx>0?1:-1);touchX=null;},{passive:true});
draw();
})();
</script>
</body>
</html>
