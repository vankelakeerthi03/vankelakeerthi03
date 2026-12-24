<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Keerthi Vankela | Software Developer</title>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@600;800&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{--ink:#fff;--soft:#e8dcff;--pink:#ff4fa3;--cyan:#3ee7ff;--gold:#ffd166;--violet:#8b5cf6}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:90px}
body{font-family:'DM Sans',system-ui,sans-serif;color:var(--ink);line-height:1.6;overflow-x:hidden;
background:linear-gradient(135deg,#2b0a5c,#7b1668,#0b4f7c,#3b1275,#8a2150);background-size:400% 400%;animation:flow 18s ease infinite;min-height:100vh}
@keyframes flow{50%{background-position:100% 100%}}
h1,h2,h3{font-family:Sora,system-ui,sans-serif;line-height:1.2}
a{color:inherit;text-decoration:none}
nav{position:sticky;top:10px;z-index:9;max-width:1050px;margin:10px auto;padding:12px 20px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;border-radius:40px;background:#ffffff1f;backdrop-filter:blur(14px);border:1px solid #ffffff33}
nav b{font:800 1.3rem Sora,sans-serif;color:var(--gold)}
nav div{display:flex;gap:4px;flex-wrap:wrap}
nav a{padding:5px 11px;border-radius:20px;transition:.3s}
nav a:hover,nav a.on{background:linear-gradient(90deg,var(--pink),var(--violet));box-shadow:0 0 18px var(--pink)}
section{max-width:1050px;margin:auto;padding:70px 20px}
.hero{min-height:85vh;display:grid;grid-template-columns:1.3fr 1fr;gap:40px;align-items:center}
h1{font-size:clamp(2.5rem,7vw,4.6rem)}
.type{font-size:1.4rem;color:var(--cyan);min-height:2.3em;margin:12px 0}
h2{font-size:2.2rem;margin-bottom:28px;text-shadow:0 0 22px var(--pink)}
.btn{display:inline-block;margin:10px 10px 0 0;padding:12px 24px;border-radius:30px;font-weight:700;background:linear-gradient(90deg,var(--pink),var(--violet),#2196f3);background-size:200%;box-shadow:0 0 20px #ff4fa388;transition:.35s}
.btn:hover{background-position:100%;transform:translateY(-4px);box-shadow:0 0 34px var(--cyan)}
a:focus-visible{outline:3px solid var(--gold)}
.orb{width:min(300px,75vw);aspect-ratio:1;margin:auto;border-radius:50%;display:grid;place-items:center;position:relative;font:800 5rem Sora,sans-serif;background:conic-gradient(var(--pink),var(--gold),var(--cyan),var(--violet),var(--pink));box-shadow:0 0 70px var(--pink)}
.orb::before{content:"";position:absolute;inset:12px;border-radius:50%;background:linear-gradient(145deg,#4a147f,#a3206e)}
.orb span{position:relative}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:20px}
.card{--c:var(--pink);padding:24px;border-radius:22px;border:1px solid #ffffff30;border-top:4px solid var(--c);background:radial-gradient(circle at var(--x,50%) var(--y,0),#ffffff40,#ffffff12 60%);transition:transform .3s,box-shadow .3s}
.card:hover{transform:translateY(-8px) scale(1.02);box-shadow:0 12px 40px var(--c)}
.card:nth-child(3n+2){--c:var(--cyan)}.card:nth-child(3n){--c:var(--gold)}
.card i{font-style:normal;font-size:2.2rem}
.card p{color:var(--soft)}
.bigp{font-size:1.15rem;max-width:70ch;margin-bottom:26px}
.project{display:grid;grid-template-columns:1fr 1.2fr;gap:28px;padding:28px;border-radius:28px;background:linear-gradient(120deg,#ff4fa344,#3ee7ff33);border:1px solid #ffffff40;box-shadow:0 0 45px #3ee7ff55}
.art{display:grid;place-items:center;min-height:230px;border-radius:20px;font-size:6rem;background:linear-gradient(135deg,#00c9a7,#2563eb,#a855f7)}
.tags span{display:inline-block;margin:8px 6px 0 0;padding:3px 12px;border-radius:20px;background:#ffffff26}
.line{border-left:4px solid;border-image:linear-gradient(var(--pink),var(--gold),var(--cyan)) 1;padding-left:22px;display:grid;gap:18px}
footer{text-align:center;padding:26px;color:var(--soft)}
.spark{position:fixed;pointer-events:none;z-index:99;animation:fade .8s forwards}
@keyframes fade{to{transform:translateY(30px) rotate(180deg) scale(0);opacity:0}}
@media(max-width:720px){.hero,.project{grid-template-columns:1fr}nav{border-radius:20px;justify-content:center}}
@media(prefers-reduced-motion:reduce){body{animation:none}html{scroll-behavior:auto}*{transition:none!important}}
</style>
</head>
<body>
<nav><b>Keerthi V.</b><div>
<a href="#home">Home</a><a href="#about">About</a><a href="#skills">Skills</a><a href="#projects">Projects</a><a href="#journey">Journey</a><a href="#contact">Contact</a>
</div></nav>

<section class="hero" id="home">
<div>
<h1>Hi, I’m Keerthi Vankela</h1>
<p class="type" id="type">Software Developer</p>
<p>Computer Science and Engineering graduate who enjoys building web applications and solving real problems with technology.</p>
<a class="btn" href="#projects">View my work</a>
<a class="btn" href="https://github.com/vankelakeerthi03" target="_blank" rel="noopener">GitHub</a>
<a class="btn" href="#contact">Contact me</a>
</div>
<div class="orb"><span>KV</span></div>
</section>

<section id="about">
<h2>About me</h2>
<p class="bigp">I have hands-on experience with Python, SQL, JavaScript, HTML, CSS and basic React. My goal is to grow as a developer and create meaningful solutions.</p>
<div class="grid">
<div class="card"><i>🎓</i><h3>CSE graduate</h3><p>B.Tech, 2022 – 2026</p></div>
<div class="card"><i>💻</i><h3>Web developer</h3><p>Building practical web applications</p></div>
<div class="card"><i>🚀</i><h3>Always learning</h3><p>Exploring new technologies</p></div>
</div>
</section>

<section id="skills">
<h2>My skills</h2>
<div class="grid">
<div class="card"><i>🐍</i><h3>Python</h3><p>Programming</p></div>
<div class="card"><i>🗄️</i><h3>SQL</h3><p>Database management</p></div>
<div class="card"><i>⚡</i><h3>JavaScript</h3><p>Web development</p></div>
<div class="card"><i>⚛️</i><h3>React JS</h3><p>Basic frontend</p></div>
<div class="card"><i>🧱</i><h3>HTML</h3><p>Web structure</p></div>
<div class="card"><i>🎨</i><h3>CSS</h3><p>Web styling</p></div>
</div>
</section>

<section id="projects">
<h2>Featured project</h2>
<article class="project">
<div class="art" role="img" aria-label="Pharmacy illustration">💊</div>
<div>
<h3>MedEase – Online Pharmacy Platform</h3>
<p>A healthcare web application that makes medicine discovery, shopping and order tracking easier.</p>
<div class="tags"><span>Python</span><span>Django</span><span>React</span><span>JavaScript</span><span>SQL</span></div>
<a class="btn" href="https://medease-frontend-zeta.vercel.app/" target="_blank" rel="noopener">Live demo</a>
<a class="btn" href="https://github.com/vankelakeerthi03/MedEase" target="_blank" rel="noopener">View code</a>
</div>
</article>
</section>

<section id="journey">
<h2>Education and experience</h2>
<div class="line">
<div class="card"><h3>B.Tech, Computer Science and Engineering</h3><p>KLM College of Engineering for Women, 2022 – 2026, 78%</p></div>
<div class="card"><h3>Full Stack Development Internship</h3><p>SmartBridge Educational Services, 6 months, 240-hour MERN training</p></div>
<div class="card"><h3>Intermediate</h3><p>Andhra Pradesh, 70%</p></div>
<div class="card"><h3>SSC</h3><p>Andhra Pradesh, 98%</p></div>
<div class="card"><h3>Certification: Quantum Fundamentals</h3><p>Qubitech / WISER, Amaravati Quantum Valley, 4 weeks, 1 credit</p></div>
</div>
</section>

<section id="contact">
<h2>Let’s build something together</h2>
<p class="bigp">I’m open to opportunities and collaborations.<br>vankelakeerthi0313@gmail.com</p>
<a class="btn" href="mailto:vankelakeerthi0313@gmail.com">Email me</a>
<a class="btn" href="https://github.com/vankelakeerthi03" target="_blank" rel="noopener">GitHub</a>
<a class="btn" href="https://vankelakeerthi03.github.io/" target="_blank" rel="noopener">Portfolio</a>
</section>
<footer>© 2026 Keerthi Vankela</footer>

<script>
const calm=matchMedia('(prefers-reduced-motion: reduce)').matches;
// typing effect
const words=['Software Developer','Python Programmer','Web Developer'],el=document.getElementById('type');
let w=0,n=0,d=1;
function type(){
  n+=d;el.textContent=words[w].slice(0,n);
  let t=d>0?90:45;
  if(n===words[w].length){d=-1;t=1400}
  else if(n===0){d=1;w=(w+1)%words.length}
  setTimeout(type,t);
}
if(!calm){el.textContent='';type()}
// cursor sparkles
let last=0;
addEventListener('pointermove',e=>{
  if(calm||Date.now()-last<45)return;last=Date.now();
  const s=document.createElement('span');s.className='spark';s.textContent='✦';
  s.style.cssText=`left:${e.clientX}px;top:${e.clientY}px;font-size:${10+Math.random()*16}px;color:hsl(${Math.random()*360} 100% 75%)`;
  document.body.append(s);setTimeout(()=>s.remove(),800);
});
// card glow follows cursor
document.querySelectorAll('.card').forEach(c=>c.onpointermove=e=>{
  const r=c.getBoundingClientRect();
  c.style.setProperty('--x',e.clientX-r.left+'px');c.style.setProperty('--y',e.clientY-r.top+'px');
});
// highlight current section in nav
const io=new IntersectionObserver(list=>list.forEach(x=>{
  if(x.isIntersecting)document.querySelectorAll('nav a').forEach(a=>a.classList.toggle('on',a.hash==='#'+x.target.id));
}),{rootMargin:'-45% 0px -50% 0px'});
document.querySelectorAll('section').forEach(s=>io.observe(s));
</script>
</body>
</html>
