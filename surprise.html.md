<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Happy New Year Sana 🎆</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
  
<style>  
body{  
  margin:0;  
  background:black;  
  height:100vh;  
  overflow:hidden;  
  font-family:"Comic Sans MS","Bradley Hand",cursive;  
  color:white;  
}  
canvas{position:absolute;top:0;left:0;}  
.note{  
  position:absolute;  
  bottom:15%;  
  width:100%;  
  text-align:center;  
  font-size:26px;  
  opacity:0;  
  animation:fadeIn 3s ease forwards;  
  animation-delay:3s;  
}  
@keyframes fadeIn{  
  to{opacity:1;}  
}  
</style>  
</head>  
  
<body>  
  
<canvas id="c"></canvas>  
  
<audio id="music" autoplay loop></audio>  
  
<div class="note">  
  <p>  
    Dear Sana,<br><br>  
    Wherever you go,<br>  
    whatever you choose,<br>  
    I hope life feels gentle to you.<br><br>  
    Happy New Year 💗<br>  
    — Puneeth  
  </p>  
</div>  
  
<script>  
const canvas=document.getElementById("c");  
const ctx=canvas.getContext("2d");  
canvas.width=innerWidth;  
canvas.height=innerHeight;  
  
const audio=document.getElementById("music");  
audio.src=localStorage.getItem("song") || "pretty-lil-baby.mp3";  
  
const actx=new (window.AudioContext||webkitAudioContext)();  
const src=actx.createMediaElementSource(audio);  
const analyser=actx.createAnalyser();  
src.connect(analyser);  
analyser.connect(actx.destination);  
analyser.fftSize=256;  
  
const data=new Uint8Array(analyser.frequencyBinCount);  
  
function fireworks(){  
  analyser.getByteFrequencyData(data);  
  const energy=data.reduce((a,b)=>a+b)/data.length;  
  
  if(energy>70){  
    let x=Math.random()*canvas.width;  
    let y=Math.random()*canvas.height/2;  
    for(let i=0;i<80;i++){  
      let a=Math.random()*Math.PI*2;  
      let s=Math.random()*6;  
      ctx.fillStyle=`hsl(${Math.random()*360},100%,70%)`;  
      ctx.fillRect(x+Math.cos(a)*s*10,y+Math.sin(a)*s*10,2,2);  
    }  
  }  
}  
  
setInterval(()=>{  
  ctx.clearRect(0,0,canvas.width,canvas.height);  
  fireworks();  
},120);  
  
</script>  
  
</body>  
</html>  
