# birthday-purple
Website kartu ucapan ulang tahun digital tema purple.
<!DOCTYPE html>
<html lang="id">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">

<title>Birthday Surprise 💜</title>

<link rel="stylesheet" href="style.css">

<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

</head>

<body>

<audio id="music" loop>
<source src="[music](https://youtu.be/FcejdBgc_58?si=g9QdfllMx46vJLIo).mp3">
</audio>

<section id="welcome">

<h1 class="title">
Press The Envelope
</h1>

<div class="envelope" onclick="openEnvelope()">

<div class="top"></div>

<div class="body"></div>

<div class="seal">💜</div>

</div>

<p>Tap untuk membuka</p>

</section>

<section id="home" class="hidden">

<img src="https://png.pngtree.com/thumb_back/fh260/background/20250423/pngtree-graceful-purple-butterflies-in-pastel-floral-arrangement-image_17218177.jpg" class="cover">

<h1 class="love">
Happy Birthday
</h1>

<h2 id="PUTRI ANANDA PERTIWI">
Nama Kamu
</h2>

<button onclick="showPage('menu')">
Open Surprise
</button>

</section>

<section id="menu" class="hidden">

<h1 class="love">
Choose Your Surprise
</h1>

<div class="grid">

<button onclick="showPage('gallery')">
📸 Gallery
</button>

<button onclick="showPage('letter')">
💌 Letter
</button>

<button onclick="toggleMusic()">
🎵 https://youtu.be/FcejdBgc_58?si=g9QdfllMx46vJLIo 
</button>

</div>

</section>

<section id="gallery" class="hidden">

<h1 class="love">
Our Memories
</h1>

<div class="slider">

<img src="[assets/photo1](https://ibb.co.com/Kps2GFQB).jpg">

</div>

<button onclick="showPage('menu')">
Back
</button>

</section>

<section id="letter" class="hidden">

<div class="paper">

<h1 class="love">
Hey Love 💜
</h1>

<p>

Selamat ulang tahun, sayangku🤍🤍🤍

Hari ini adalah hari yang sangat spesial karena pada hari inilah seseorang yang begitu berarti dalam hidupku lahir ke dunia. Aku ingin mengucapkan terima kasih karena selama ini kamu telah menjadi bagian terindah dalam hidupku. Kehadiranmu membawa banyak kebahagiaan, warna, dan makna yang tidak pernah aku bayangkan sebelumnya. Bersamamu, aku belajar tentang cinta, kesabaran, pengertian, dan bagaimana menghargai setiap momen yang kita lalui bersama. Di hari ulang tahunmu ini, aku berdoa semoga semua impian, harapan, dan cita-cita yang kamu perjuangkan dapat terwujud satu per satu. Semoga setiap langkah yang kamu ambil selalu dimudahkan, setiap usaha yang kamu lakukan membuahkan hasil yang terbaik, dan setiap tantangan yang datang dapat kamu hadapi dengan kuat. Aku juga berharap kamu selalu diberikan kesehatan, kebahagiaan, ketenangan hati, dan umur yang penuh berkah. Aku berharap kita bisa terus menciptakan banyak kenangan indah bersama, melewati berbagai cerita, merayakan lebih banyak kebahagiaan, dan saling menguatkan dalam setiap perjalanan hidup. Semoga hubungan kita selalu dipenuhi dengan cinta, kepercayaan, pengertian, dan kebahagiaan yang terus tumbuh dari waktu ke waktu.

Aku sayang kamu, hari ini, besok, dan di setiap hari yang akan datang. 🥰🤍🎂🎉

💜

</p>

</div>

<button onclick="showPage('menu')">
Back
</button>

</section>

<script src="script.js"></script>

</body>
</html>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{

font-family:Poppins,sans-serif;

background:
linear-gradient(
180deg,
#240046,
#5a189a,
#7b2cbf
);

overflow:hidden;

color:white;

height:100vh;
}

section{

height:100vh;

display:flex;

flex-direction:column;

justify-content:center;

align-items:center;

padding:20px;

text-align:center;
}

.hidden{
display:none;
}

.title,
.love{

font-family:'Great Vibes';

font-size:60px;

margin-bottom:20px;
}

.envelope{

width:300px;
height:220px;

position:relative;

cursor:pointer;
}

.body{

position:absolute;

bottom:0;

width:100%;
height:160px;

background:#f5ebe0;

border-radius:10px;
}

.top{

position:absolute;

width:100%;
height:120px;

background:#e0aaff;

clip-path:
polygon(
0 0,
50% 100%,
100% 0
);

transform-origin:top;

transition:1s;
}

.seal{

position:absolute;

left:50%;
top:60%;

transform:
translate(-50%,-50%);

font-size:35px;
}

.open .top{

transform:
rotateX(180deg);
}

.cover{

width:220px;
height:220px;

border-radius:20px;

object-fit:cover;

border:5px solid white;

margin-bottom:20px;
}

button{

padding:12px 25px;

border:none;

border-radius:15px;

background:#c77dff;

color:white;

font-weight:bold;

margin-top:15px;

cursor:pointer;
}

.grid{

display:grid;

grid-template-columns:
1fr 1fr;

gap:20px;
}

.slider{

display:flex;

overflow-x:auto;

gap:15px;

width:100%;
padding:20px;
}

.slider img{

width:220px;
height:300px;

object-fit:cover;

border-radius:20px;

border:3px solid white;
}

.paper{

background:
rgba(255,255,255,.15);

backdrop-filter:blur(12px);

padding:25px;

border-radius:20px;

max-width:600px;
}

.paper p{

line-height:2;
}

.heart{

position:fixed;

font-size:25px;

animation:up 6s linear;
}

@keyframes up{

from{
transform:
translateY(100vh);
}

to{
transform:
translateY(-200px);
}
}

function openEnvelope(){

document
.querySelector(".envelope")
.classList.add("open");

setTimeout(()=>{

document
.getElementById("welcome")
.classList.add("hidden");

document
.getElementById("home")
.classList.remove("hidden");

document
.getElementById("music")
.play();

},1000);
}

function showPage(id){

document
.querySelectorAll("section")
.forEach(x=>{

if(x.id !== id)
x.classList.add("hidden");

});

document
.getElementById(id)
.classList.remove("hidden");
}

function toggleMusic(){

let m =
document.getElementById("music");

if(m.paused){

m.play();

}else{

m.pause();

}
}

function heart(){

let h =
document.createElement("div");

h.innerHTML="💜";

h.className="heart";

h.style.left=
Math.random()*100+"vw";

document.body.appendChild(h);

setTimeout(()=>{

h.remove();

},6000);
}

setInterval(
heart,
500
);
