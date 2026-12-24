<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Harmony Hive - Together in Balance</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
body{background:#fffaf2;color:#263238}
header{position:sticky;top:0;background:#fff;padding:15px 6%;display:flex;justify-content:space-between;align-items:center;box-shadow:0 2px 12px #0001;z-index:10}
.logo{font-size:24px;font-weight:bold;color:#6a4c00}
.logo span{color:#d99a16}
nav a{margin:0 12px;color:#263238;text-decoration:none;font-weight:bold}
.btn{background:#d99a16;color:#fff;border:0;padding:12px 20px;border-radius:25px;cursor:pointer;font-weight:bold}
.btn:hover{background:#b97f0d}
.hero{min-height:82vh;display:flex;align-items:center;padding:60px 8%;background:linear-gradient(120deg,#fff3d6,#e8f5e9)}
.hero h1{font-size:58px;line-height:1.1;margin:15px 0}
.hero h1 em{color:#d99a16}
.hero p{font-size:19px;max-width:620px;line-height:1.6;margin-bottom:25px}
.tag{letter-spacing:3px;color:#8a6508;font-weight:bold;font-size:13px}
section{padding:65px 8%}
h2{font-size:40px;text-align:center;margin-bottom:12px}
.sub{text-align:center;color:#666;margin-bottom:35px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:22px}
.card{background:#fff;border-radius:20px;padding:28px;box-shadow:0 8px 25px #0001}
.card h3{font-size:23px;margin:12px 0}
.card p{color:#666;line-height:1.5;margin-bottom:18px}
.icon{font-size:42px}
.tools{display:flex;gap:12px;flex-wrap:wrap;justify-content:center;margin-bottom:30px}
.tools button,.tools input{padding:11px 18px;border-radius:25px;border:1px solid #ddd;background:#fff}
.tools button.active{background:#263238;color:#fff}
.price{font-weight:bold;color:#b97f0d}
footer{background:#263238;color:#fff;text-align:center;padding:35px}
dialog{border:0;border-radius:20px;padding:30px;width:min(420px,90vw);margin:auto}
dialog input{width:100%;padding:13px;margin:10px 0;border:1px solid #ccc;border-radius:10px}
.close{float:right;background:none;border:0;font-size:22px;cursor:pointer}
@media(max-width:700px){nav{display:none}.hero h1{font-size:40px}h2{font-size:32px}}
</style>
</head>
<body>

<header>
<div class="logo">Harmony <span>HIVE</span></div>
<nav>
<a href="#home">Home</a>
<a href="#experiences">Experiences</a>
<a href="#events">Events</a>
<a href="#people">Speakers</a>
</nav>
<button class="btn" onclick="openLogin()">Sign in</button>
</header>

<main id="home" class="hero">
<div>
<div class="tag">WHERE CULTURE MEETS WELLNESS</div>
<h1>Find your <em>harmony</em><br>in every moment.</h1>
<p>Discover spiritual conversations, soulful music and mindful yoga experiences that bring us together.</p>
<a href="#events"><button class="btn">Explore events</button></a>
</div>
</main>

<section id="experiences">
<h2>Gather. Listen. Grow.</h2>
<p class="sub">Choose an experience that speaks to you.</p>
<div class="grid">
<div class="card"><div class="icon">🕌</div><h3>Spiritual Speeches</h3><p>Inspiring voices from diverse faiths and traditions.</p><button class="btn" onclick="filterEvents('Spiritual')">Explore talks</button></div>
<div class="card"><div class="icon">🎵</div><h3>Music and Dance</h3><p>Instrumental performances, classical dance and more.</p><button class="btn" onclick="filterEvents('Music')">Explore performances</button></div>
<div class="card"><div class="icon">🧘</div><h3>Yoga and Exercise</h3><p>Find balance through movement, breath and wellbeing.</p><button class="btn" onclick="filterEvents('Yoga')">Explore sessions</button></div>
</div>
</section>

<section id="events">
<h2>Upcoming Events</h2>
<p class="sub">Sample event listings for Harmony Hive.</p>
<div class="tools">
<button class="active" onclick="filterEvents('All',this)">All</button>
<button onclick="filterEvents('Spiritual',this)">Spiritual</button>
<button onclick="filterEvents('Music',this)">Music</button>
<button onclick="filterEvents('Yoga',this)">Yoga</button>
<input id="search" placeholder="Search events" oninput="showEvents()">
</div>
<div class="grid" id="eventGrid"></div>
</section>

<section id="people">
<h2>Speakers and Artists</h2>
<p class="sub">Voices, artists and guides.</p>
<div class="grid" id="peopleGrid"></div>
</section>

<footer>
<h3>Harmony Hive</h3>
<p>Together in balance.</p>
<p>Sample listings. No real transactions.</p>
</footer>

<dialog id="box">
<button class="close" onclick="box.close()">×</button>
<div id="boxContent"></div>
</dialog>

<script>
const events=[
{title:"Spiritual Talk by Maulana Syed Noor Miya",cat:"Spiritual",city:"Hyderabad",date:"10 Jan 2027",price:499},
{title:"Spiritual Talk by Muhammad Ajmal Raza Qadri",cat:"Spiritual",city:"Hyderabad",date:"17 Jan 2027",price:499},
{title:"Spiritual Talk by Adv. Faiz Syed",cat:"Spiritual",city:"Mumbai",date:"24 Jan 2027",price:399},
{title:"Spiritual Talk by Sheikh Meraj Rabbani",cat:"Spiritual",city:"Hyderabad",date:"31 Jan 2027",price:499},
{title:"Spiritual Talk by Maulana Salman Azhari",cat:"Spiritual",city:"Mumbai",date:"7 Feb 2027",price:499},
{title:"Classical Flute Evening",cat:"Music",city:"Chennai",date:"14 Feb 2027",price:699},
{title:"Bharatanatyam Performance",cat:"Music",city:"Bengaluru",date:"21 Feb 2027",price:599},
{title:"Morning Yoga Session",cat:"Yoga",city:"Hyderabad",date:"28 Feb 2027",price:299},
{title:"Meditation and Breathwork",cat:"Yoga",city:"Pune",date:"7 Mar 2027",price:349}
];

const people=[
"Maulana Syed Noor Miya",
"Muhammad Ajmal Raza Qadri",
"Adv. Faiz Syed",
"Sheikh Meraj Rabbani",
"Maulana Salman Azhari"
];

let selected="All";
const box=document.getElementById("box");

function filterEvents(cat,btn){
selected=cat;
document.querySelectorAll(".tools button").forEach(b=>b.classList.remove("active"));
if(btn)btn.classList.add("active");
showEvents();
document.getElementById("events").scrollIntoView({behavior:"smooth"});
}

function showEvents(){
const q=document.getElementById("search").value.toLowerCase();
const list=events.filter(e=>(selected==="All"||e.cat===selected)&&e.title.toLowerCase().includes(q));
document.getElementById("eventGrid").innerHTML=list.length?list.map(e=>`
<div class="card">
<small>${e.cat}</small>
<h3>${e.title}</h3>
<p>📍 ${e.city}<br>📅 ${e.date}</p>
<p class="price">₹${e.price}</p>
<button class="btn" onclick="book('${e.title}')">Book ticket</button>
</div>`).join(""):"<p>No events found.</p>";
}

function book(title){
boxContent.innerHTML=`<h3>Book Ticket</h3><p>${title}</p>
<input id="name" placeholder="Your name">
<input id="phone" placeholder="Mobile number">
<button class="btn" onclick="confirmBooking('${title}')">Confirm booking</button>`;
box.showModal();
}

function confirmBooking(title){
const name=document.getElementById("name").value;
if(!name)return alert("Name enter chey");
localStorage.setItem("booking",title);
boxContent.innerHTML=`<h3>Booking Successful ✅</h3><p>${name}, nee ticket book ayindi.</p><p>${title}</p>`;
}

function openLogin(){
boxContent.innerHTML=`<h3>Demo Sign In</h3>
<input id="loginName" placeholder="Your name">
<input placeholder="Email address">
<button class="btn" onclick="login()">Sign in</button>`;
box.showModal();
}

function login(){
const name=document.getElementById("loginName").value;
if(!name)return alert("Name enter chey");
localStorage.setItem("user",name);
boxContent.innerHTML=`<h3>Welcome, ${name} 👋</h3><p>Nuvvu sign in ayyavu.</p>`;
}

document.getElementById("peopleGrid").innerHTML=people.map(p=>`
<div class="card"><div class="icon">🎙️</div><h3>${p}</h3><p>Spiritual Speaker</p></div>`).join("");

showEvents();
</script>
</body>
</html>
