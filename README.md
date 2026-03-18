# Love

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Jithin ❤️ Reddy</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script><style>
body {
    margin: 0;
    overflow: hidden;
    font-family: 'Segoe UI', sans-serif;
    background: radial-gradient(circle at center, #120014, #000000);
}

.content {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    text-align: center;
    color: white;
    z-index: 10;
}

h1 {
    font-size: 42px;
    color: #ff4da6;
    text-shadow: 0 0 25px #ff4da6;
}

p {
    font-size: 18px;
    max-width: 420px;
    margin: auto;
    line-height: 1.6;
}

.btns {
    margin-top: 18px;
    display: flex;
    gap: 15px;
    justify-content: center;
}

button {
    padding: 12px 25px;
    font-size: 18px;
    border-radius: 25px;
    border: none;
    background: #ff4da6;
    color: white;
    cursor: pointer;
    box-shadow: 0 0 20px #ff4da6;
    transition: 0.3s;
}

button:hover { transform: scale(1.1); }

#noBtn {
    position: relative;
    background: #444;
    box-shadow: 0 0 10px #888;
}

.heartFloat {
    position: absolute;
    color: red;
    animation: float 5s linear infinite;
}

@keyframes float {
    0% { transform: translateY(100vh); opacity: 1; }
    100% { transform: translateY(-10vh); opacity: 0; }
}
</style></head><body><audio autoplay loop>
    <source src="your-music.mp3" type="audio/mp3">
</audio><div class="content">
    <h1 id="typing"></h1>
    <p>
        From the moment I saw you, my world changed ❤️<br>
        Your smile is my happiness, your voice is my peace 💖<br><br>
        MISS REDDY... you are my forever 💍<br>
        Will you be mine?
    </p><div class="btns">
    <button onclick="yesClick()">YES 💖</button>
    <button id="noBtn" onmouseover="moveNo()">NO 😜</button>
</div>

</div><script>
// Typing
let text = "I LOVE YOU MISS REDDY ❤️";
let i = 0;
function typing(){
    if(i < text.length){
        document.getElementById("typing").innerHTML += text.charAt(i);
        i++;
        setTimeout(typing, 70);
    }
}
typing();

// YES click
function yesClick(){
    alert("💍 SHE SAID YES ❤️\nJITHIN CHOWDARY ❤️ MISS REDDY");
}

// NO button runs away
function moveNo(){
    let btn = document.getElementById("noBtn");
    let x = Math.random() * (window.innerWidth - 100);
    let y = Math.random() * (window.innerHeight - 50);
    btn.style.position = "absolute";
    btn.style.left = x + "px";
    btn.style.top = y + "px";
}

// Floating hearts
setInterval(()=>{
    let h = document.createElement("div");
    h.className = "heartFloat";
    h.innerHTML = "❤️";
    h.style.left = Math.random()*100 + "vw";
    h.style.fontSize = (Math.random()*20+10)+"px";
    document.body.appendChild(h);
    setTimeout(()=>h.remove(),5000);
},250);

// 3D HEART
let scene = new THREE.Scene();
let camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
let renderer = new THREE.WebGLRenderer({alpha:true});
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

let x=0,y=0;
let shape = new THREE.Shape();
shape.moveTo(x,y);
shape.bezierCurveTo(x,y,x-2,y-2,x-4,y);
shape.bezierCurveTo(x-6,y+3,x-3,y+6,x,y+8);
shape.bezierCurveTo(x+3,y+6,x+6,y+3,x+4,y);
shape.bezierCurveTo(x+2,y-2,x,y,x,y);

let geo = new THREE.ExtrudeGeometry(shape,{depth:2,bevelEnabled:true,bevelSize:1,bevelThickness:1});
let mat = new THREE.MeshPhongMaterial({color:0xff0040, shininess:100});
let heart = new THREE.Mesh(geo,mat);
scene.add(heart);

let light = new THREE.PointLight(0xffffff,1);
light.position.set(10,10,10);
scene.add(light);
scene.add(new THREE.AmbientLight(0x404040));

camera.position.z=20;

function animate(){
    requestAnimationFrame(animate);
    heart.rotation.y+=0.01;
    heart.rotation.x+=0.005;
    renderer.render(scene,camera);
}
animate();

window.addEventListener('resize',()=>{
    camera.aspect=window.innerWidth/window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
});
</script></body>
</html>
