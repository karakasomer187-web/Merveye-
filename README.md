<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kadınlar Günün Kutlu Olsun</title>

<style>

body{
margin:0;
padding:0;
background:linear-gradient(135deg,#ff9ecf,#ffcce6);
font-family:Arial, sans-serif;
text-align:center;
overflow:hidden;
height:100vh;
display:flex;
align-items:center;
justify-content:center;
flex-direction:column;
}

h1{
font-size:40px;
color:white;
text-shadow:2px 2px 10px rgba(0,0,0,0.3);
}

p{
font-size:20px;
color:white;
}

.heart{
font-size:70px;
cursor:pointer;
animation:beat 1.2s infinite;
}

@keyframes beat{
0%{transform:scale(1)}
50%{transform:scale(1.2)}
100%{transform:scale(1)}
}

#message{
display:none;
margin-top:20px;
font-size:22px;
color:white;
max-width:500px;
line-height:1.6;
}

.heartRain{
position:absolute;
top:-50px;
color:red;
font-size:20px;
animation:fall linear forwards;
}

@keyframes fall{
to{
transform:translateY(110vh);
opacity:0;
}
}

</style>
</head>

<body>

<h1>Kadınlar Günün Kutlu Olsun 💐</h1>
<p>Kalbe dokun...</p>

<div class="heart" onclick="surprise()">❤️</div>

<div id="message">
Seninle tanıştığım günden beri hayatım daha güzel.<br><br>
Gülüşün dünyamı aydınlatıyor.<br><br>
Hayatımın en değerli parçasısın.<br><br>
Seni her geçen gün daha çok seviyorum ❤️
</div>

<audio id="music" loop>
<source src="delikiz.mp3" type="audio/mpeg">
</audio>

<script>

function surprise(){

document.getElementById("message").style.display="block";

document.getElementById("music").play();

startHearts();

}

function startHearts(){

setInterval(createHeart,300);

}

function createHeart(){

const heart=document.createElement("div");

heart.classList.add("heartRain");

heart.innerHTML="❤️";

heart.style.left=Math.random()*100+"vw";

heart.style.animationDuration=(Math.random()*3+2)+"s";

document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},5000);

}

</script>

</body>
</html>
