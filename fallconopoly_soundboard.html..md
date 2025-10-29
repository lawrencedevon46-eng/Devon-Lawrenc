#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>FallConopoly BBYO Soundboard</title>  
<style>  
    body {  
        font-family: Arial, sans-serif;  
        background: #fef9f1;  
        text-align: center;  
        margin: 0;  
        padding: 20px;  
    }  
    h1 { color: #0047AB; }  
    .section { margin: 20px 0; }  
    .buttons { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin-bottom:10px; }  
    button {  
        padding: 12px 20px;  
        border: none;  
        border-radius: 12px;  
        font-size: 14px;  
        color: #fff;  
        cursor: pointer;  
        transition: transform 0.1s;  
    }  
    button:active { transform: scale(0.95); }  
    /* Section colors */  
    .opening { background: #0047AB; }  
    .rules { background: #F5A623; }  
    .setup { background: #50E3C2; color:#000; }  
    .gameplay { background: #D0021B; }  
    .host { background: #9013FE; }  
    .closing { background: #F8E71C; color:#000; }  
    .stopall { background:#FF6600; color:#fff; }  
</style>  
</head>  
<body>  
  
<h1>FallConopoly BBYO Soundboard</h1>  
  
<!-- Opening -->  
<div class="section">  
    <h2>Opening</h2>  
    <div class="buttons">  
        <button class="opening" onclick="playSound('M1')">M1 - Upbeat Hype</button>  
        <button class="opening" onclick="stopSound('M1')">Stop M1</button>  
        <button class="opening" onclick="playSound('SFX1')">SFX1 - Air Horn x2</button>  
        <button class="opening" onclick="playSound('SFX2')">SFX2 - Crowd Cheer</button>  
        <button class="opening" onclick="playSound('SFX3')">SFX3 - Dun Dun Dun</button>  
    </div>  
</div>  
  
<!-- Rules -->  
<div class="section">  
    <h2>Rules</h2>  
    <div class="buttons">  
        <button class="rules" onclick="playSound('SFX4')">SFX4 - Dun Dun Dun</button>  
        <button class="rules" onclick="playSound('SFX5')">SFX5 - Crowd Cheer</button>  
        <button class="rules" onclick="playSound('M2')">M2 - Light Game Show</button>  
        <button class="rules" onclick="stopSound('M2')">Stop M2</button>  
    </div>  
</div>  
  
<!-- Quick Setup -->  
<div class="section">  
    <h2>Quick Setup</h2>  
    <div class="buttons">  
        <button class="setup" onclick="playSound('M3')">M3 - Energetic Track</button>  
        <button class="setup" onclick="stopSound('M3')">Stop M3</button>  
        <button class="setup" onclick="playSound('SFX6')">SFX6 - Air Horn</button>  
    </div>  
</div>  
  
<!-- Gameplay -->  
<div class="section">  
    <h2>Gameplay</h2>  
    <div class="buttons">  
        <button class="gameplay" onclick="playSound('M4')">M4 - Background Loop</button>  
        <button class="gameplay" onclick="stopSound('M4')">Stop M4</button>  
        <button class="gameplay" onclick="playSound('SFX7')">SFX7 - Air Horn</button>  
        <button class="gameplay" onclick="playSound('SFX8')">SFX8 - Crowd Cheer</button>  
        <button class="gameplay" onclick="playSound('SFX9')">SFX9 - Cash Register</button>  
        <button class="gameplay" onclick="playSound('SFX10')">SFX10 - Dun Dun Dun</button>  
        <button class="gameplay" onclick="playSound('SFX16')">SFX16 - Train Horn</button>  
    </div>  
</div>  
  
<!-- Host Reactions -->  
<div class="section">  
    <h2>Host Reactions</h2>  
    <div class="buttons">  
        <button class="host" onclick="playSound('M5')">M5 - Stinger</button>  
        <button class="host" onclick="stopSound('M5')">Stop M5</button>  
        <button class="host" onclick="playSound('SFX11')">SFX11 - Oh no!</button>  
        <button class="host" onclick="playSound('SFX12')">SFX12 - D’oh / Oops</button>  
        <button class="host" onclick="playSound('SFX13')">SFX13 - Small Cheer</button>  
    </div>  
</div>  
  
<!-- Closing -->  
<div class="section">  
    <h2>Closing</h2>  
    <div class="buttons">  
        <button class="closing" onclick="playSound('M6')">M6 - Victorious Theme</button>  
        <button class="closing" onclick="stopSound('M6')">Stop M6</button>  
        <button class="closing" onclick="playSound('M7')">M7 - Hype Exit</button>  
        <button class="closing" onclick="stopSound('M7')">Stop M7</button>  
        <button class="closing" onclick="playSound('SFX14')">SFX14 - Air Horn</button>  
        <button class="closing" onclick="playSound('SFX15')">SFX15 - Crowd Cheer</button>  
    </div>  
</div>  
  
<!-- Stop All -->  
<div class="section">  
    <h2>Controls</h2>  
    <div class="buttons">  
        <button class="stopall" onclick="stopAllSounds()">Stop All Sounds</button>  
    </div>  
</div>  
  
<script>  
const sounds = {  
    "M1": {src: "https://freesound.org/data/previews/466/466584_1001541-lq.mp3", loop: true, audio: null},  
    "M2": {src: "https://freesound.org/data/previews/466/466591_1001541-lq.mp3", loop: true, audio: null},  
    "M3": {src: "https://freesound.org/data/previews/466/466592_1001541-lq.mp3", loop: true, audio: null},  
    "M4": {src: "https://freesound.org/data/previews/466/466594_1001541-lq.mp3", loop: true, audio: null},  
    "M5": {src: "https://freesound.org/data/previews/466/466596_1001541-lq.mp3", loop: true, audio: null},  
    "M6": {src: "https://freesound.org/data/previews/466/466598_1001541-lq.mp3", loop: true, audio: null},  
    "M7": {src: "https://freesound.org/data/previews/466/466599_1001541-lq.mp3", loop: true, audio: null},  
    "SFX1": {src: "https://freesound.org/data/previews/320/320655_5260872-lq.mp3", loop: false, audio: null},  
    "SFX2": {src: "https://freesound.org/data/previews/178/178506_3248244-lq.mp3", loop: false, audio: null},  
    "SFX3": {src: "https://freesound.org/data/previews/269/269540_5121236-lq.mp3", loop: false, audio: null},  
    "SFX4": {src: "https://freesound.org/data/previews/269/269540_5121236-lq.mp3", loop: false, audio: null},  
    "SFX5": {src: "https://freesound.org/data/previews/178/178506_3248244-lq.mp3", loop: false, audio: null},  
    "SFX6": {src: "https://freesound.org/data/previews/320/320655_5260872-lq.mp3", loop: false, audio: null},  
    "SFX7": {src: "https://freesound.org/data/previews/320/320655_5260872-lq.mp3", loop: false, audio: null},  
    "SFX8": {src: "https://freesound.org/data/previews/178/178506_3248244-lq.mp3", loop: false, audio: null},  
    "SFX9": {src: "https://freesound.org/data/previews/412/412854_5121236-lq.mp3", loop: false, audio: null},  
    "SFX10": {src: "https://freesound.org/data/previews/269/269540  
