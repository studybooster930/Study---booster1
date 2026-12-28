<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#166534">
<link rel="manifest" href="manifest.webmanifest">
<title>Study Booster</title>
<style>
:root{font-family:system-ui,-apple-system,"Noto Sans Devanagari",sans-serif;color:#17211b;background:#f3f7f3}
*{box-sizing:border-box}body{margin:0}.app{max-width:680px;margin:auto;padding:18px 14px 40px}
header{background:linear-gradient(135deg,#14532d,#16a34a);color:white;padding:22px;border-radius:22px}
h1{margin:0 0 5px;font-size:25px}p{margin:5px 0}.muted{color:#64736a;font-size:13px}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:9px;margin:14px 0}
.stat,.panel{background:white;border:1px solid #e1e9e2;border-radius:16px;padding:14px}
.stat b{display:block;font-size:24px;color:#166534}.stat span{font-size:12px;color:#64736a}
nav{display:flex;gap:8px;margin:14px 0;flex-wrap:wrap}
button{border:0;border-radius:12px;padding:11px 14px;background:#e4eee6;color:#14532d;font-weight:650;font-size:14px}
button.active,.primary{background:#166534;color:white}.panel{margin-top:12px}
h2{font-size:19px;margin:2px 0 12px}.task{display:flex;align-items:center;gap:10px;padding:12px 0;border-bottom:1px solid #edf1ed}
.task:last-child{border:0}.task input{width:19px;height:19px;accent-color:#16a34a}.task label{flex:1}
progress{width:100%;height:10px;accent-color:#16a34a;margin:12px 0}
.item{display:flex;justify-content:space-between;gap:10px;padding:12px 0;border-bottom:1px solid #edf1ed}
.item:last-child{border:0}.time{font-size:12px;color:#64736a}
select,textarea{width:100%;padding:12px;border:1px solid #ccd9ce;border-radius:11px;background:white;font:inherit;margin:6px 0 12px}
textarea{min-height:80px}.row{display:flex;align-items:center;justify-content:space-between;gap:10px}
.big{font-size:28px;font-weight:750;color:#166534}
small{color:#64736a}.hidden{display:none}.hint{background:#f0f7f1;padding:12px;border-radius:12px;font-size:13px;color:#365640}
</style>
</head>
<body><main class="app">
<header><h1>📚 Study Booster</h1><p>कक्षा 11वीं · Bihar Board · Hindi Medium · PCMB</p><small style="color:#e4f5e7">छोटे कदम • नियमित पढ़ाई • बेहतर तैयारी</small></header>
<section class="stats">
<div class="stat"><b>1h</b><span>शुरुआती समय</span></div>
<div class="stat"><b>8h</b><span>अंतिम लक्ष्य</span></div>
<div class="stat"><b id="doneCount">0/6</b><span>आज के टास्क</span></div>
</section>
<nav>
<button class="active" data-tab="home">होम</button><button data-tab="schedule">टाइम टेबल</button><button data-tab="progress">प्रोग्रेस</button>
</nav>
<section id="home" class="panel">
<h2>आज का मिशन 🎯</h2><p class="muted">पूरा होने पर टास्क पर टिक लगाएँ।</p>
<div id="tasks"></div><progress id="bar" value="0" max="6"></progress>
<p id="percent" class="muted">0% लक्ष्य पूरा</p>
</section>
<section id="schedule" class="panel hidden">
<h2>रोज का टाइम टेबल</h2>
<div class="item"><div><b>रसायन विज्ञान</b><div class="time">सुबह 6:00–7:00</div></div><b>1 घंटा</b></div>
<div class="item"><div><b>भौतिक विज्ञान</b><div class="time">सुबह 8:00–9:00</div></div><b>1 घंटा</b></div>
<div class="item"><div><b>गणित</b><div class="time">सुबह 9:30–10:30</div></div><b>1 घंटा</b></div>
<div class="item"><div><b>जीव विज्ञान</b><div class="time">सुबह 10:30–11:30</div></div><b>1 घंटा</b></div>
<div class="item"><div><b>ऑनलाइन क्लास</b><div class="time">दोपहर 2:00–4:00</div></div><b>2 घंटे</b></div>
<div class="item"><div><b>रिवीजन और अभ्यास</b><div class="time">शाम 5:00–6:00</div></div><b>1 घंटा</b></div>
<p class="hint">यह 8 घंटे के लक्ष्य का नमूना है। ऑनलाइन क्लास सहित कुल 7 घंटे दिखाए गए हैं; बाकी 1 घंटा अपनी सुविधा से जोड़ें। नींद, भोजन और आराम का समय जरूर रखें।</p>
</section>
<section id="progress" class="panel hidden">
<h2>30 दिन का चैलेंज</h2>
<div class="row"><button id="prev">−</button><div style="text-align:center"><div class="big" id="dayNum">1</div><small>दिन / 30</small></div><button id="next">+</button></div>
<p class="muted">आज का सुझाया गया लक्ष्य</p><div class="big" id="target">1.5 घंटे</div>
<label for="actual">आज वास्तव में कितने घंटे पढ़े?</label>
<select id="actual"><option>1 घंटा</option><option>1.5 घंटे</option><option>2 घंटे</option><option>3 घंटे</option><option>4 घंटे</option><option>5 घंटे</option><option>6 घंटे</option><option>7 घंटे</option><option>8 घंटे</option></select>
<label for="notes">आज क्या सीखा?</label><textarea id="notes" placeholder="आज मैंने क्या पढ़ा..."></textarea>
<button class="primary" id="save">आज की रिपोर्ट सेव करें</button><p id="saved" class="muted" aria-live="polite"></p>
</section>
<p class="hint" style="margin-top:14px">टिप: 25 मिनट पढ़ें, 5 मिनट ब्रेक लें। शुरुआत में कम समय रखें और धीरे-धीरे बढ़ाएँ।</p>
</main>
<script>
const taskNames=["Chemistry पढ़ना","Physics पढ़ना","Mathematics अभ्यास","Biology पढ़ना","Online Class करना","Revision करना"];
let checks=JSON.parse(localStorage.getItem("sb-checks")||"[]");
let day=Number(localStorage.getItem("sb-day")||1);
const tasks=document.getElementById("tasks");
function renderTasks(){tasks.innerHTML="";taskNames.forEach((name,i)=>{let d=document.createElement("div");d.className="task";let c=document.createElement("input");c.type="checkbox";c.checked=checks.includes(i);c.id="t"+i;c.addEventListener("change",()=>{checks=c.checked?[...checks,i]:checks.filter(x=>x!==i);localStorage.setItem("sb-checks",JSON.stringify(checks));renderTasks()});let l=document.createElement("label");l.htmlFor=c.id;l.textContent=name;d.append(c,l);tasks.append(d)});document.getElementById("doneCount").textContent=checks.length+"/6";document.getElementById("bar").value=checks.length;document.getElementById("percent").textContent=Math.round(checks.length/6*100)+"% लक्ष्य पूरा"}
renderTasks();
document.querySelectorAll("nav button").forEach(b=>b.onclick=()=>{document.querySelectorAll("nav button").forEach(x=>x.classList.remove("active"));b.classList.add("active");["home","schedule","progress"].forEach(id=>document.getElementById(id).classList.toggle("hidden",id!==b.dataset.tab))});
function updateDay(){document.getElementById("dayNum").textContent=day;let h=day<=5?1.5:day<=10?2:day<=15?3:day<=20?4:day<=25?5:6;document.getElementById("target").textContent=h+" घंटे";localStorage.setItem("sb-day",day)}
document.getElementById("prev").onclick=()=>{day=Math.max(1,day-1);updateDay()};document.getElementById("next").onclick=()=>{day=Math.min(30,day+1);updateDay()};updateDay();
document.getElementById("save").onclick=()=>{localStorage.setItem("sb-actual",document.getElementById("actual").value);localStorage.setItem("sb-notes",document.getElementById("notes").value);document.getElementById("saved").textContent="रिपोर्ट इस मोबाइल में सेव हो गई।"};
document.getElementById("actual").value=localStorage.getItem("sb-actual")||"1 घंटा";document.getElementById("notes").value=localStorage.getItem("sb-notes")||"";
if("serviceWorker" in navigator)window.addEventListener("load",()=>navigator.serviceWorker.register("./sw.js"));
</script></body></html>
