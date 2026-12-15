<!DOCTYPE html>
<html lang="kk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Smart Help Pro</title>

<style>
:root {
 --primary:#6558e8;
 --primary2:#8879ff;
 --bg:#f4f5fb;
 --surface:#ffffff;
 --text:#20223a;
 --muted:#858ba3;
 --border:#e9eaf2;
 --success:#16a879;
 --shadow:0 8px 30px rgba(35,35,80,.06);
}
body.dark {
 --bg:#141625;
 --surface:#202337;
 --text:#f3f3ff;
 --muted:#a5abc4;
 --border:#343750;
 --shadow:0 8px 30px #0003;
}
* {box-sizing:border-box}
body {
 margin:0;
 background:var(--bg);
 color:var(--text);
 font-family:Arial,sans-serif;
 transition:.2s;
}
button,input,textarea {font:inherit}
button {cursor:pointer}
.app {display:flex;min-height:100vh}
.sidebar {
 width:250px;
 background:var(--surface);
 border-right:1px solid var(--border);
 padding:25px 16px;
 position:fixed;
 top:0;bottom:0;left:0;
 z-index:5;
}
.brand {
 font-size:23px;
 font-weight:800;
 color:var(--primary);
 padding:8px 12px 30px;
}
.brand span {color:var(--text)}
.menu-title {
 color:var(--muted);
 font-size:11px;
 font-weight:bold;
 letter-spacing:1.5px;
 padding:12px;
}
.nav {
 width:100%;
 display:flex;
 align-items:center;
 gap:12px;
 border:0;
 background:transparent;
 color:var(--muted);
 padding:13px;
 border-radius:10px;
 text-align:left;
 margin:3px 0;
}
.nav:hover,.nav.active {
 background:#6558e815;
 color:var(--primary);
}
.nav .ico {font-size:19px}
.sidebar-bottom {
 position:absolute;
 bottom:25px;
 left:16px;right:16px;
 padding:15px;
 background:var(--bg);
 border-radius:12px;
 font-size:12px;
 color:var(--muted);
}
.main {
 margin-left:250px;
 width:calc(100% - 250px);
 padding:25px 35px;
 max-width:1600px;
}
.topbar {
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:15px;
 margin-bottom:28px;
}
.topbar h2 {margin:0;font-size:22px}
.top-actions {display:flex;gap:10px;align-items:center}
.icon-btn {
 background:var(--surface);
 color:var(--text);
 border:1px solid var(--border);
 border-radius:10px;
 padding:10px 13px;
}
.page {display:none}
.page.active {display:block}
.welcome {
 background:linear-gradient(120deg,#5145c9,#9283ff);
 border-radius:20px;
 color:white;
 padding:30px;
 position:relative;
 overflow:hidden;
}
.welcome h1 {font-size:30px;margin:0 0 12px}
.welcome p {line-height:1.6;color:#efedff;max-width:650px}
.welcome .tag {
 display:inline-block;
 background:#ffffff25;
 padding:7px 12px;
 border-radius:30px;
 font-size:12px;
}
.welcome .big-icon {
 position:absolute;
 right:45px;top:35px;
 font-size:90px;
 opacity:.22;
}
.stats {
 display:grid;
 grid-template-columns:repeat(4,1fr);
 gap:15px;
 margin:22px 0;
}
.card {
 background:var(--surface);
 border:1px solid var(--border);
 border-radius:15px;
 padding:20px;
 box-shadow:var(--shadow);
}
.stat-icon {font-size:25px}
.stat-number {font-size:27px;font-weight:bold;margin:12px 0 5px}
.muted {color:var(--muted);font-size:13px}
.section-head {
 display:flex;
 justify-content:space-between;
 align-items:center;
 margin:30px 0 15px;
 gap:12px;
}
.section-head h3 {margin:0;font-size:19px}
.btn {
 border:0;
 border-radius:9px;
 padding:11px 16px;
 background:var(--primary);
 color:white;
 font-weight:bold;
}
.btn:hover {filter:brightness(1.1)}
.btn.secondary {
 background:#6558e815;
 color:var(--primary);
}
.features {
 display:grid;
 grid-template-columns:repeat(3,1fr);
 gap:15px;
}
.feature {
 cursor:pointer;
 transition:.2s;
}
.feature:hover {transform:translateY(-4px)}
.feature-icon {font-size:30px}
.feature h3 {margin:13px 0 8px}
.feature p {font-size:13px;color:var(--muted);line-height:1.6}
.search {
 width:100%;
 padding:14px;
 border:1px solid var(--border);
 border-radius:10px;
 background:var(--surface);
 color:var(--text);
 outline-color:var(--primary);
 margin:10px 0 18px;
}
.categories {
 display:flex;
 flex-wrap:wrap;
 gap:9px;
 margin-bottom:18px;
}
.chip {
 padding:9px 14px;
 border-radius:25px;
 border:1px solid var(--border);
 background:var(--surface);
 color:var(--muted);
 cursor:pointer;
}
.chip.active {
 background:var(--primary);
 color:white;
 border-color:var(--primary);
}
.faq-list {display:grid;gap:10px}
.faq-item {
 background:var(--surface);
 border:1px solid var(--border);
 border-radius:12px;
 overflow:hidden;
}
.faq-q {
 padding:17px;
 display:flex;
 justify-content:space-between;
 cursor:pointer;
 font-weight:bold;
 gap:12px;
}
.faq-a {
 display:none;
 padding:0 17px 17px;
 color:var(--muted);
 line-height:1.7;
 font-size:14px;
}
.faq-item.open .faq-a {display:block}
.faq-item.open .arrow {transform:rotate(180deg)}
.arrow {transition:.2s}
.chat-layout {
 display:grid;
 grid-template-columns:1fr 270px;
 gap:16px;
}
.chat-window {
 height:390px;
 overflow-y:auto;
 padding:17px;
 background:var(--bg);
 border-radius:12px;
 margin-bottom:13px;
}
.message {
 padding:12px 15px;
 border-radius:13px;
 margin:10px 0;
 max-width:85%;
 font-size:14px;
 line-height:1.6;
 overflow-wrap:anywhere;
}
.bot {
 background:var(--surface);
 border:1px solid var(--border);
}
.user {
 background:var(--primary);
 color:white;
 margin-left:auto;
}
.chat-form {display:flex;gap:8px}
.chat-form input {
 flex:1;
 min-width:0;
 border:1px solid var(--border);
 border-radius:9px;
 background:var(--surface);
 color:var(--text);
 padding:13px;
}
.quick {
 display:flex;
 flex-wrap:wrap;
 gap:7px;
 margin-top:12px;
}
.quick button {
 border:1px solid var(--border);
 color:var(--primary);
 background:var(--surface);
 padding:8px 10px;
 border-radius:8px;
 font-size:12px;
}
.guide-item {
 display:flex;
 gap:14px;
 padding:17px 0;
 border-bottom:1px solid var(--border);
}
.number {
 width:38px;height:38px;
 display:grid;place-items:center;
 background:#6558e818;
 color:var(--primary);
 border-radius:50%;
 font-weight:bold;
 flex-shrink:0;
}
.guide-item p {color:var(--muted);font-size:13px;line-height:1.5}
.progress {
 height:9px;
 background:var(--bg);
 border-radius:10px;
 overflow:hidden;
 margin:15px 0;
}
.progress-bar {
 height:100%;
 width:0%;
 background:var(--primary);
 transition:.3s;
}
.form-input {
 width:100%;
 padding:13px;
 border:1px solid var(--border);
 border-radius:9px;
 background:var(--surface);
 color:var(--text);
 margin:8px 0;
}
textarea.form-input {min-height:110px}
.feedback-layout {
 display:grid;
 grid-template-columns:1fr 1fr;
 gap:18px;
}
.rating {
 display:flex;
 gap:10px;
 margin:15px 0;
}
.star {
 border:0;
 background:var(--bg);
 padding:10px;
 border-radius:8px;
 font-size:22px;
}
.star.selected {background:#fff0bd}
.notice {
 padding:13px;
 background:#e1f7ed;
 color:#12835c;
 border-radius:9px;
 margin-top:12px;
 display:none;
}
footer {
 text-align:center;
 padding:25px;
 color:var(--muted);
 font-size:12px;
}
.toast {
 position:fixed;
 right:20px;
 bottom:20px;
 background:#20223a;
 color:white;
 padding:15px 20px;
 border-radius:10px;
 display:none;
 z-index:20;
 box-shadow:var(--shadow);
}
@media(max-width:1050px) {
 .stats {grid-template-columns:repeat(2,1fr)}
 .features {grid-template-columns:repeat(2,1fr)}
}
@media(max-width:750px) {
 .sidebar {
  width:65px;
  padding:18px 7px;
 }
 .brand {font-size:0;padding:10px 5px 25px}
 .brand:after {content:"💠";font-size:23px}
 .menu-title,.nav .label,.sidebar-bottom {display:none}
 .nav {justify-content:center;padding:13px 5px}
 .main {margin-left:65px;width:calc(100% - 65px);padding:18px 13px}
 .chat-layout {grid-template-columns:1fr}
 .welcome .big-icon {display:none}
 .feedback-layout {grid-template-columns:1fr}
}
@media(max-width:450px) {
 .stats {grid-template-columns:1fr 1fr;gap:9px}
 .features {grid-template-columns:1fr}
 .card {padding:15px}
 .welcome {padding:22px}
 .welcome h1 {font-size:25px}
 .topbar h2 {font-size:18px}
}
</style>
</head>

<body>
<div class="app">

<aside class="sidebar">
 <div class="brand">💠 <span>Smart Help</span></div>

 <div class="menu-title">БАСҚАРУ</div>

 <button class="nav active" data-page="home">
  <span class="ico">▦</span><span class="label">Басты бет</span>
 </button>
 <button class="nav" data-page="faq">
  <span class="ico">❓</span><span class="label">FAQ сұрақтар</span>
 </button>
 <button class="nav" data-page="chat">
  <span class="ico">🤖</span><span class="label">Чат-көмекші</span>
 </button>
 <button class="nav" data-page="guide">
  <span class="ico">📚</span><span class="label">Нұсқаулық</span>
 </button>
 <button class="nav" data-page="feedback">
  <span class="ico">✉️</span><span class="label">Кері байланыс</span>
 </button>

 <div class="sidebar-bottom">
  <b>Smart Help Pro</b>
  <p>Интерактивті көмек жүйесі</p>
  Version 2.0
 </div>
</aside>

<main class="main">

 <div class="topbar">
  <h2 id="pageTitle">Басты бет</h2>
  <div class="top-actions">
   <span class="muted">Көмек орталығы</span>
   <button class="icon-btn" onclick="toggleTheme()">🌙</button>
  </div>
 </div>

 <!-- HOME -->
 <section class="page active" id="home">
  <div class="welcome">
   <span class="tag">WELCOME TO SMART HELP PRO</span>
   <h1>Сәлеметсіз бе! 👋</h1>
   <p>
    Сізге қажетті ақпаратты жылдам табуға,
    сұрақтарыңызға жауап алуға және жүйені
    тиімді пайдалануға көмектесеміз.
   </p>
   <button class="btn" onclick="openPage('chat')">
    Көмек алу →
   </button>
   <div class="big-icon">💠</div>
  </div>

  <div class="stats">
   <div class="card">
    <div class="stat-icon">📖</div>
    <div class="stat-number">06</div>
    <div class="muted">FAQ сұрақтары</div>
   </div>
   <div class="card">
    <div class="stat-icon">🤖</div>
    <div class="stat-number">24/7</div>
    <div class="muted">Чат-көмекші</div>
   </div>
   <div class="card">
    <div class="stat-icon">📚</div>
    <div class="stat-number">04</div>
    <div class="muted">Оқыту қадамдары</div>
   </div>
   <div class="card">
    <div class="stat-icon">⚡</div>
    <div class="stat-number">Pro</div>
    <div class="muted">Интерактивті жүйе</div>
   </div>
  </div>

  <div class="section-head">
   <h3>Негізгі мүмкіндіктер</h3>
  </div>

  <div class="features">
   <div class="card feature" onclick="openPage('faq')">
    <div class="feature-icon">❓</div>
    <h3>FAQ орталығы</h3>
    <p>Жиі қойылатын сұрақтарға дайын жауаптар.</p>
    <span class="muted">Ашу →</span>
   </div>
   <div class="card feature" onclick="openPage('chat')">
    <div class="feature-icon">🤖</div>
    <h3>Smart Bot</h3>
    <p>Автоматты көмекшімен сұхбаттасыңыз.</p>
    <span class="muted">Ашу →</span>
   </div>
   <div class="card feature" onclick="openPage('guide')">
    <div class="feature-icon">📚</div>
    <h3>Қадамдық нұсқаулық</h3>
    <p>Қосымшаны пайдалану жолдарын үйреніңіз.</p>
    <span class="muted">Ашу →</span>
   </div>
  </div>
 </section>

 <!-- FAQ -->
 <section class="page" id="faq">
  <div class="card">
   <h3>❓ Білім базасы</h3>
   <p class="muted">Сұрағыңызды іздеңіз немесе категорияны таңдаңыз.</p>
   <input class="search" id="faqSearch"
    placeholder="🔍 Сұрақ бойынша іздеу..."
    oninput="filterFAQ()">

   <div class="categories">
    <button class="chip active" onclick="setCategory('all',this)">Барлығы</button>
    <button class="chip" onclick="setCategory('general',this)">Жалпы</button>
    <button class="chip" onclick="setCategory('system',this)">Жүйе</button>
    <button class="chip" onclick="setCategory('support',this)">Көмек</button>
   </div>

   <div class="faq-list" id="faqList">

    <div class="faq-item" data-category="general">
     <div class="faq-q" onclick="toggleFAQ(this)">
      Smart Help дегеніміз не? <span class="arrow">⌄</span>
     </div>
     <div class="faq-a">
      Smart Help — пайдаланушыға ақпарат пен көмек беруге арналған интерактивті веб-қосымша.
     </div>
    </div>

    <div class="faq-item" data-category="general">
     <div class="faq-q" onclick="toggleFAQ(this)">
      Жүйенің негізгі мақсаты қандай? <span class="arrow">⌄</span>
     </div>
     <div class="faq-a">
      Пайдаланушының қажетті ақпаратты тез табуына және қосымшаны оңай пайдалануына көмектесу.
     </div>
    </div>

    <div class="faq-item" data-category="system">
     <div class="faq-q" onclick="toggleFAQ(this)">
      Қосымша телефонда жұмыс істей ме? <span class="arrow">⌄</span>
     </div>
     <div class="faq-a">
      Иә. Интерфейс компьютерге, планшетке және смартфонға бейімделген.
     </div>
    </div>

    <div class="faq-item" data-category="system">
     <div class="faq-q" onclick="toggleFAQ(this)">
      Қараңғы режимді қалай қосамын? <span class="arrow">⌄</span>
     </div>
     <div class="faq-a">
      Жоғарғы оң жақтағы 🌙 батырмасын басыңыз.
     </div>
    </div>

    <div class="faq-item" data-category="support">
     <div class="faq-q" onclick="toggleFAQ(this)">
      Чат-бот не істейді? <span class="arrow">⌄</span>
     </div>
     <div class="faq-a">
      Чат-бот алдын ала бағдарламаланған жауаптарды пайдаланушының сұрағына сәйкес ұсынады.
     </div>
    </div>

    <div class="faq-item" data-category="support">
     <div class="faq-q" onclick="toggleFAQ(this)">
      Кері байланысты қалай жіберемін? <span class="arrow">⌄</span>
     </div>
     <div class="faq-a">
      Кері байланыс бөліміне кіріп, аты-жөніңізді, электрондық поштаңызды және пікіріңізді енгізіңіз.
     </div>
    </div>

   </div>
   <p class="muted" id="faqCount">6 сұрақ көрсетілді</p>
  </div>
 </section>

 <!-- CHAT -->
 <section class="page" id="chat">
  <div class="chat-layout">
   <div class="card">
    <h3>🤖 Smart Bot</h3>
    <p class="muted">Виртуалды көмекші • Автоматты режим</p>

    <div class="chat-window" id="chatWindow">
     <div class="message bot">
      Сәлеметсіз бе! 👋 Мен Smart Bot көмекшісімін.
      Сізге қалай көмектесе аламын?
     </div>
    </div>

    <div class="chat-form">
     <input id="chatInput" placeholder="Хабарлама жазыңыз..."
      onkeydown="if(event.key==='Enter')sendMessage()">
     <button class="btn" onclick="sendMessage()">➤</button>
    </div>

    <div class="quick">
     <button onclick="quickAsk('Нұсқаулық керек')">📚 Нұсқаулық</button>
     <button onclick="quickAsk('Қате пайда болды')">⚠️ Қате</button>
     <button onclick="quickAsk('FAQ туралы')">❓ FAQ</button>
    </div>
   </div>

   <div class="card">
    <h3>Көмек мәзірі</h3>
    <p class="muted">Жылдам әрекеттер</p>
    <button class="btn secondary" style="width:100%;margin:6px 0"
     onclick="openPage('faq')">FAQ ашу</button>
    <button class="btn secondary" style="width:100%;margin:6px 0"
     onclick="openPage('guide')">Нұсқаулық ашу</button>
    <button class="btn secondary" style="width:100%;margin:6px 0"
     onclick="openPage('feedback')">Кері байланыс</button>
    <hr style="border:0;border-top:1px solid var(--border);margin:20px 0">
    <p class="muted">Ескерту: чат-бот демонстрациялық жауаптар негізінде жұмыс істейді.</p>
   </div>
  </div>
 </section>

 <!-- GUIDE -->
 <section class="page" id="guide">
  <div class="card">
   <h3>📚 Интерактивті оқу нұсқаулығы</h3>
   <p class="muted">Төмендегі қадамдарды орындап, оқу прогресін белгілеңіз.</p>
   <div class="progress">
    <div class="progress-bar" id="progressBar"></div>
   </div>
   <b id="progressText">0 / 4 қадам аяқталды</b>

   <div id="steps">
    <div class="guide-item">
     <input type="checkbox" onchange="updateProgress()" class="step-check">
     <div><b>1. Жүйемен танысу</b>
      <p>Smart Help басты бетін ашып, негізгі бөлімдерді қараңыз.</p>
     </div>
    </div>
    <div class="guide-item">
     <input type="checkbox" onchange="updateProgress()" class="step-check">
     <div><b>2. FAQ бөлімін пайдалану</b>
      <p>Жиі қойылатын сұрақтарды ашып, жауаптарымен танысыңыз.</p>
     </div>
    </div>
    <div class="guide-item">
     <input type="checkbox" onchange="updateProgress()" class="step-check">
     <div><b>3. Чат-ботты тексеру</b>
      <p>Виртуалды көмекшіге бірнеше сұрақ қойыңыз.</p>
     </div>
    </div>
    <div class="guide-item">
     <input type="checkbox" onchange="updateProgress()" class="step-check">
     <div><b>4. Кері байланыс қалдыру</b>
      <p>Жүйенің жұмысына өз бағаңызды беріңіз.</p>
     </div>
    </div>
   </div>
   <button class="btn secondary" onclick="resetProgress()">Қайта бастау</button>
  </div>
 </section>

 <!-- FEEDBACK -->
 <section class="page" id="feedback">
  <div class="feedback-layout">
   <div class="card">
    <h3>✉️ Кері байланыс</h3>
    <p class="muted">Жүйенің сапасын жақсартуға көмектесіңіз.</p>

    <form id="feedbackForm">
     <input class="form-input" id="userName"
      placeholder="Аты-жөніңіз" required>
     <input class="form-input" id="userEmail"
      type="email" placeholder="Email мекенжайы" required>
     <textarea class="form-input" id="userComment"
      placeholder="Пікіріңізді жазыңыз..." required></textarea>
     <button class="btn" type="submit">Пікірді жіберу</button>
    </form>
    <div class="notice" id="feedbackNotice"></div>
   </div>

   <div class="card">
    <h3>⭐ Қосымшаны бағалаңыз</h3>
    <p class="muted">Smart Help жұмысына баға беріңіз.</p>
    <div class="rating">
     <button class="star" onclick="rate(1)">⭐</button>
     <button class="star" onclick="rate(2)">⭐</button>
     <button class="star" onclick="rate(3)">⭐</button>
     <button class="star" onclick="rate(4)">⭐</button>
     <button class="star" onclick="rate(5)">⭐</button>
    </div>
    <p id="ratingText" class="muted">Баға әлі таңдалмады.</p>
    <hr style="border:0;border-top:1px solid var(--border);margin:20px 0">
    <h3>Біздің мақсатымыз</h3>
    <p class="muted" style="line-height:1.8">
     Пайдаланушыға түсінікті интерфейс, жылдам ақпарат және қолжетімді көмек ұсыну.
    </p>
   </div>
  </div>
 </section>

 <footer>
  <b>💠 Smart Help Pro</b>
  <p>29-тапсырма | Интерактивті қосымшада пайдаланушыға көмек көрсету тәсілдері</p>
  <p>© 2026 Smart Help Pro | Оқу жобасы</p>
 </footer>

</main>
</div>

<div class="toast" id="toast"></div>

<script>
const titles = {
 home:"Басты бет",
 faq:"FAQ сұрақтар",
 chat:"Чат-көмекші",
 guide:"Қолдану нұсқаулығы",
 feedback:"Кері байланыс"
};

function openPage(name) {
 document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
 document.getElementById(name).classList.add("active");
 document.querySelectorAll(".nav").forEach(n=>{
  n.classList.toggle("active",n.dataset.page===name);
 });
 document.getElementById("pageTitle").textContent=titles[name];
 window.scrollTo(0,0);
}

document.querySelectorAll(".nav").forEach(btn=>{
 btn.addEventListener("click",()=>openPage(btn.dataset.page));
});

function toggleTheme() {
 document.body.classList.toggle("dark");
 let dark=document.body.classList.contains("dark");
 localStorage.setItem("smartTheme",dark?"dark":"light");
 document.querySelector(".icon-btn").textContent=dark?"☀️":"🌙";
}

if(localStorage.getItem("smartTheme")==="dark") {
 document.body.classList.add("dark");
 document.querySelector(".icon-btn").textContent="☀️";
}

function toggleFAQ(el) {
 el.parentElement.classList.toggle("open");
}

let category="all";

function setCategory(value,button) {
 category=value;
 document.querySelectorAll(".chip").forEach(c=>c.classList.remove("active"));
 button.classList.add("active");
 filterFAQ();
}

function filterFAQ() {
 let query=document.getElementById("faqSearch").value.toLowerCase();
 let items=document.querySelectorAll(".faq-item");
 let count=0;

 items.forEach(item=>{
  let matchesText=item.innerText.toLowerCase().includes(query);
  let matchesCategory=category==="all"||item.dataset.category===category;
  let visible=matchesText&&matchesCategory;
  item.style.display=visible?"block":"none";
  if(visible) count++;
 });
 document.getElementById("faqCount").textContent=count+" сұрақ көрсетілді";
}

function addMessage(text,type) {
 let box=document.getElementById("chatWindow");
 let msg=document.createElement("div");
 msg.className="message "+type;
 msg.textContent=text;
 box.appendChild(msg);
 box.scrollTop=box.scrollHeight;
}

function sendMessage() {
 let input=document.getElementById("chatInput");
 let text=input.value.trim();
 if(!text) return;

 addMessage(text,"user");
 input.value="";

 let q=text.toLowerCase();
 let answer="Бұл сұраққа дайын жауап табылмады. FAQ бөлімін немесе нұсқаулықты пайдаланып көріңіз.";

 if(q.includes("сәлем")||q.includes("салем"))
  answer="Сәлеметсіз бе! Smart Help Pro жүйесіне қош келдіңіз! 😊";
 else if(q.includes("нұсқаулық")||q.includes("инструкция"))
  answer="Нұсқаулық бөліміне өтіп, төрт қадамды орындаңыз.";
 else if(q.includes("қате"))
  answer="Қате туралы хабарламаны оқыңыз. Қажет болса, FAQ бөлімін тексеріңіз.";
 else if(q.includes("faq")||q.includes("сұрақ"))
  answer="FAQ бөлімінде алты негізгі сұрақтың жауабы орналасқан.";
 else if(q.includes("чат"))
  answer="Мен автоматты виртуалды көмекшімін. Сұрақтарыңызға дайын жауаптар негізінде жауап беремін.";
 else if(q.includes("рахмет")||q.includes("рақмет"))
  answer="Әрқашан көмектесуге дайынмын! Сәттілік! 😊";
 else if(q.includes("телефон"))
  answer="Иә, Smart Help Pro смартфондарға бейімделген.";
 else if(q.includes("мақсат"))
  answer="Жобаның мақсаты — пайдаланушыға ақпаратты жылдам әрі түсінікті жеткізу.";

 setTimeout(()=>addMessage(answer,"bot"),350);
}

function quickAsk(text) {
 document.getElementById("chatInput").value=text;
 sendMessage();
}

function updateProgress() {
 let checks=[...document.querySelectorAll(".step-check")];
 let done=checks.filter(c=>c.checked).length;
 let percent=done/checks.length*100;
 document.getElementById("progressBar").style.width=percent+"%";
 document.getElementById("progressText").textContent=
  done+" / 4 қадам аяқталды";
 localStorage.setItem("smartProgress",JSON.stringify(checks.map(c=>c.checked)));
}

function resetProgress() {
 document.querySelectorAll(".step-check").forEach(c=>c.checked=false);
 localStorage.removeItem("smartProgress");
 updateProgress();
}

let saved=JSON.parse(localStorage.getItem("smartProgress")||"null");
if(saved) {
 document.querySelectorAll(".step-check").forEach((c,i)=>c.checked=!!saved[i]);
 updateProgress();
}

document.getElementById("feedbackForm").addEventListener("submit",function(e) {
 e.preventDefault();
 let name=document.getElementById("userName").value.trim();
 let email=document.getElementById("userEmail").value.trim();
 let comment=document.getElementById("userComment").value.trim();

 if(!name||!email||!comment) {
  showToast("Барлық өрістерді толтырыңыз!");
  return;
 }

 let records=JSON.parse(localStorage.getItem("smartFeedback")||"[]");
 records.push({
  name:name,
  email:email,
  comment:comment,
  date:new Date().toLocaleString()
 });
 localStorage.setItem("smartFeedback",JSON.stringify(records));

 let notice=document.getElementById("feedbackNotice");
 notice.style.display="block";
 notice.textContent="Рақмет, "+name+"! Пікіріңіз осы құрылғыда сақталды.";
 this.reset();
});

function rate(value) {
 document.querySelectorAll(".star").forEach((s,i)=>{
  s.classList.toggle("selected",i<value);
 });
 document.getElementById("ratingText").textContent=
  "Сіздің бағаңыз: "+value+" / 5";
 localStorage.setItem("smartRating",value);
}

function showToast(text) {
 let toast=document.getElementById("toast");
 toast.textContent=text;
 toast.style.display="block";
 setTimeout(()=>toast.style.display="none",2500);
}
</script>
</body>
</html>
