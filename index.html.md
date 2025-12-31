<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>For Sana 💗</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
  
<style>  
body{  
  margin:0;  
  height:100vh;  
  display:flex;  
  justify-content:center;  
  align-items:center;  
  background:linear-gradient(180deg,#ffd6e8,#ffb3d9);  
  font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;  
  color:#7a123c;  
  text-align:center;  
}  
.box{  
  background:#fff0f6;  
  padding:35px 25px;  
  border-radius:26px;  
  width:90%;  
  max-width:420px;  
  box-shadow:0 20px 35px rgba(255,105,180,0.3);  
}  
h1{font-size:34px;margin-bottom:10px;}  
input{  
  padding:14px;  
  width:90%;  
  border-radius:14px;  
  border:none;  
  margin-top:15px;  
  font-size:16px;  
}  
button{  
  margin-top:20px;  
  padding:14px 26px;  
  border:none;  
  border-radius:25px;  
  background:#ff4f8b;  
  color:white;  
  font-size:17px;  
}  
.choice{  
  background:#ffe4ef;  
  padding:12px;  
  border-radius:16px;  
  margin:8px 0;  
  cursor:pointer;  
}  
.choice:hover{background:#ffd1e6;}  
.hidden{display:none;}  
#typedName{font-size:40px;margin-top:10px;}  
</style>  
</head>  
  
<body>  
  
<audio id="bgm" autoplay loop>  
  <source src="pretty-lil-baby.mp3" type="audio/mpeg">  
</audio>  
  
<div class="box" id="lockBox">  
  <h1>🔐 Enter to unlock</h1>  
  <p>(only for Sana)</p>  
  <input type="password" id="pass" placeholder="hint: her name 💗">  
  <br>  
  <button onclick="unlock()">Unlock</button>  
</div>  
  
<div class="box hidden" id="content">  
  <div id="typedName"></div>  
  
  <h3>🎵 Choose a vibe</h3>  
  <div class="choice" onclick="setSong('pretty-lil-baby.mp3')">Pretty Lil Baby</div>  
  <div class="choice" onclick="setSong('tere-liye.mp3')">Tere Liye – Atif</div>  
  <div class="choice" onclick="setSong('high-on-you.mp3')">High On You</div>  
  
  <h3>📍 Choose a place</h3>  
  <div class="choice" onclick="savePlace('Rainy Coorg ☁️')">Rainy Coorg</div>  
  <div class="choice" onclick="savePlace('Quiet beach 🌊')">Quiet beach</div>  
  <div class="choice" onclick="savePlace('Late-night café ☕')">Late café</div>  
  
  <button onclick="location.href='surprise.html'">  
    Open Surprise 🎁  
  </button>  
</div>  
  
<script>  
function unlock(){  
  if(pass.value.toLowerCase()=="sana"){  
    lockBox.classList.add("hidden");  
    content.classList.remove("hidden");  
    typeName("Hey Sana 💗");  
  } else alert("Almost…");  
}  
  
function typeName(text){  
  let i=0;  
  let el=document.getElementById("typedName");  
  let t=setInterval(()=>{  
    el.innerHTML+=text.charAt(i);  
    i++; if(i>=text.length) clearInterval(t);  
  },140);  
}  
  
function setSong(song){  
  localStorage.setItem("song",song);  
  bgm.src=song; bgm.play();  
}  
  
function savePlace(place){  
  localStorage.setItem("place",place);  
}  
</script>  
  
</body>  
</html>  
