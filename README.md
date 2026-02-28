<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>THE TWAN FILES</title>
<style>
/* Basic body / hacker terminal setup */
body {
    margin:0;
    background:black;
    color:#00ff88;
    font-family: "Courier New", monospace;
    overflow:hidden;
    position:relative;
}

/* Glitch overlay flicker */
body::before {
    content:"";
    position:absolute;
    top:0; left:0;
    width:100%; height:100%;
    background: repeating-linear-gradient(
        0deg,
        rgba(0,255,136,0.05),
        rgba(0,255,136,0.05) 2px,
        transparent 2px,
        transparent 4px
    );
    animation: flicker 0.2s infinite;
    pointer-events:none;
}
@keyframes flicker {0% {opacity:0.9;}50%{opacity:1;}100%{opacity:0.9;}}

/* Matrix falling code background */
#matrix {
    position:fixed;
    top:0;
    left:0;
    width:100%;
    height:100%;
    z-index:-1;
    color:#00ff88;
    font-family: monospace;
    font-size:14px;
    overflow:hidden;
    opacity:0.1;
}

/* Centered login */
.center {
    position:absolute;
    top:50%;
    left:50%;
    transform:translate(-50%,-50%);
    text-align:center;
}

input {
    background:black;
    border:1px solid #00ff88;
    color:#00ff88;
    padding:8px;
    text-align:center;
}

button {
    background:black;
    border:1px solid #00ff88;
    color:#00ff88;
    padding:6px 15px;
    cursor:pointer;
    margin-top:10px;
}

/* Hidden pages */
.hidden {display:none;}
.terminal {
    padding:30px;
    height:100vh;
    overflow-y:auto;
}

/* File list style */
.file {
    cursor:pointer;
    margin:10px 0;
}
.file:hover {color:white;}

/* Glitch text animation for file content */
.glitch {
    display:inline-block;
    animation: glitchAnim 1s infinite;
}
@keyframes glitchAnim {
    0% {opacity:1; transform:translate(0px,0px);}
    20% {opacity:0.8; transform:translate(-1px,1px);}
    40% {opacity:1; transform:translate(1px,-1px);}
    60% {opacity:0.9; transform:translate(-1px,0px);}
    80% {opacity:1; transform:translate(1px,1px);}
    100% {opacity:1; transform:translate(0px,0px);}
}
</style>
</head>
<body>

<!-- MATRIX BACKGROUND -->
<canvas id="matrix"></canvas>

<!-- LOGIN PAGE -->
<div id="login" class="center">
    <h1>▓▓▓ THE TWAN FILES ▓▓▓</h1>
    <p>ACCESS GATEWAY INITIALIZED</p>
    <p>Enter Passphrase:</p>
    <input type="password" id="passwordInput">
    <br>
    <button onclick="checkPassword()">ENTER</button>
    <p id="error"></p>
</div>

<!-- FILE LIST PAGE -->
<div id="fileList" class="terminal hidden">
    <h2>> TWAN DIRECTORY</h2>
    <div id="filesContainer"></div>
</div>

<!-- FILE VIEW PAGE -->
<div id="fileView" class="terminal hidden">
    <pre id="fileContent"></pre>
</div>

<script>
// ---------------- MATRIX BACKGROUND ----------------
const canvas = document.getElementById("matrix");
const ctx = canvas.getContext("2d");
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;
const letters = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*()_+-=[]{}|;:',.<>/?".split("");
const fontSize = 14;
const columns = canvas.width / fontSize;
const drops = Array(Math.floor(columns)).fill(0);

function drawMatrix(){
    ctx.fillStyle = "rgba(0,0,0,0.05)";
    ctx.fillRect(0,0,canvas.width,canvas.height);
    ctx.fillStyle = "#00ff88";
    ctx.font = fontSize + "px monospace";
    for(let i=0;i<drops.length;i++){
        const text = letters[Math.floor(Math.random()*letters.length)];
        ctx.fillText(text, i*fontSize, drops[i]*fontSize);
        if(drops[i]*fontSize > canvas.height && Math.random() > 0.975) drops[i]=0;
        drops[i]++;
    }
}
setInterval(drawMatrix,50);

// ---------------- FILE SYSTEM ----------------
const files = [
    {name: "THE CONSTITUTIONAL VALUE OF TWAN", content: `• Loyalty above all.\n• Secrecy is survival.\n• Unity ensures power.\n`},
    {name: "PUNISHMENTS..", content: `1. Neural Override — System disruption at first warning.\n2. Blackout Isolation — Forced log-off and signal block.\n3. Memory Fragmentation — Data access revoked temporarily.\n4. Flash Override — Sudden interface glitches.\n5. Contact Revocation — All network comms disabled.\n6. Permanent Removal — User flagged from main directory.\n7. Internal Lockdown — Restricted access to all files.\n8. Obsidian Wrath — Account trace initiated.\n9. Identity Deletion — Digital footprint erased.\n10. Digital Exile — Complete ban from TWAN network.\n`},
    {name: "THE MEMBERS", content: `1. Shannon — Slave Dynasty\n2. Aahil — Ming Dynasty\n3. Ahmed — King of Slaves\n4. Amr — L-CET\n5. Kris — THE GUY..\n6. Zayan — CHARGER\n7. Aadhinath — STICKMAN\n8. Mike — THE ENDGAME\n`}
];

// ---------------- PASSWORD CHECK ----------------
function checkPassword() {
    const password = document.getElementById("passwordInput").value;
    if(password==="region"){
        document.getElementById("login").classList.add("hidden");
        showFileList();
    } else {
        document.getElementById("error").innerText="ACCESS DENIED — TRACE INITIATED.";
    }
}

// ---------------- SHOW FILE LIST ----------------
function showFileList() {
    const container = document.getElementById("filesContainer");
    container.innerHTML="";
    files.forEach((file,index)=>{
        const div = document.createElement("div");
        div.className="file";
        div.innerText="📁 "+file.name;
        div.onclick=()=>openFile(index);
        container.appendChild(div);
    });
    document.getElementById("fileList").classList.remove("hidden");
}

// ---------------- TYPEWRITER EFFECT ----------------
function typeWriter(text, element, callback){
    let i=0;
    function typing(){
        if(i<text.length){
            let char = text.charAt(i);
            // Randomly glitch letters
            if(Math.random()<0.05 && char!="\n") char = letters[Math.floor(Math.random()*letters.length)];
            element.innerHTML+=`<span class="glitch">${char}</span>`;
            i++;
            setTimeout(typing,25);
        } else if(callback){ callback(); }
    }
    typing();
}

// ---------------- OPEN FILE ----------------
function openFile(index){
    const file = files[index];
    const fileView = document.getElementById("fileView");
    const fileContent = document.getElementById("fileContent");
    document.getElementById("fileList").classList.add("hidden");
    fileView.classList.remove("hidden");
    fileContent.innerHTML=`> Opening file: ${file.name}\n---------------------------------\n\n`;

    // Fake surveillance log while typing
    const logInterval = setInterval(()=>{
        if(Math.random()<0.1){
            fileContent.innerHTML+=`> Monitoring: Operator Sigma detected\n`;
            fileView.scrollTop = fileView.scrollHeight;
        }
    },2000);

    typeWriter(file.content, fileContent, ()=>{
        clearInterval(logInterval);
        // Start 10s countdown before returning
        let countdown=10;
        const countdownElem = document.createElement("div");
        countdownElem.innerText=`Returning to directory in ${countdown} seconds...`;
        fileContent.appendChild(countdownElem);
        const cdInterval=setInterval(()=>{
            countdown--;
            countdownElem.innerText=`Returning to directory in ${countdown} seconds...`;
            if(countdown<=0){
                clearInterval(cdInterval);
                fileView.classList.add("hidden");
                showFileList();
            }
        },1000);
    });
}
</script>

</body>
</html>
