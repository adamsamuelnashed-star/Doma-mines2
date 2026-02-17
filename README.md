<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Doma Mines</title>

<style>
*{box-sizing:border-box}
body{
  margin:0;
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  font-family:Arial,Helvetica,sans-serif;
  color:#fff;
  background:
    radial-gradient(circle at 20% 30%, rgba(56,189,248,0.25), transparent 40%),
    radial-gradient(circle at 80% 70%, rgba(139,92,246,0.25), transparent 40%),
    linear-gradient(135deg,#020617,#020617);
  overflow:hidden;
}
.bg-shape{
  position:absolute;
  width:300px;
  height:300px;
  border-radius:50%;
  filter:blur(120px);
  animation: float 10s infinite alternate ease-in-out;
}
.bg1{background:#2563eb; top:-100px; left:-100px;}
.bg2{background:#9333ea; bottom:-120px; right:-120px; animation-delay:3s;}
@keyframes float{from{transform:translateY(0)}to{transform:translateY(40px)}}

.game{
  background:#020617;
  padding:20px;
  border-radius:18px;
  width:390px;
  box-shadow:0 0 30px rgba(0,0,0,.7);
  z-index:2;
}
.title{
  text-align:center;
  font-size:26px;
  font-weight:bold;
  margin-bottom:10px;
  background:linear-gradient(90deg,#38bdf8,#a855f7);
  -webkit-background-clip:text;
  -webkit-text-fill-color:transparent;
}
.balance{
  text-align:center;
  margin-bottom:10px;
  font-size:18px;
}
.controls{
  display:flex;
  justify-content:space-between;
  margin-bottom:10px;
}
input{
  width:70px;
  padding:6px;
  border-radius:6px;
  border:none;
}
button{
  padding:8px 12px;
  border-radius:8px;
  border:none;
  cursor:pointer;
  background:linear-gradient(135deg,#2563eb,#7c3aed);
  color:#fff;
  font-weight:bold;
}
.grid{
  display:grid;
  grid-template-columns:repeat(5,1fr);
  gap:8px;
  margin-top:10px;
}
.cell{
  background:#1e293b;
  height:58px;
  border-radius:10px;
  display:flex;
  justify-content:center;
  align-items:center;
  cursor:pointer;
  font-size:22px;
  transition:.2s;
}
.cell:hover{transform:scale(1.05)}
.cell.open.safe{background:linear-gradient(135deg,#16a34a,#22c55e)}
.cell.open.mine{background:linear-gradient(135deg,#dc2626,#991b1b)}
.stats{
  margin-top:12px;
  display:flex;
  justify-content:space-between;
  align-items:center;
}
.recharge{
  margin-top:10px;
  width:100%;
  background:linear-gradient(135deg,#16a34a,#22c55e);
  display:none;
}
</style>
</head>

<body>

<div class="bg-shape bg1"></div>
<div class="bg-shape bg2"></div>

<div class="game">
  <div class="title">🔥 Doma😍 🔥</div>

  <div class="balance">💰 الرصيد: <span id="balance">100</span> جنيه</div>

  <div class="controls">
    <div>
      رهان:
      <input type="number" id="bet" min="10" value="10">
    </div>
    <div>
      ألغام:
      <input type="number" id="mines" min="1" max="24" value="3">
    </div>
  </div>

  <button onclick="startGame()" style="width:100%">Start</button>

  <div class="grid" id="grid"></div>

  <div class="stats">
    <div>Multiplier: <span id="mult">1.00x</span></div>
    <button onclick="cashOut()">Cash Out</button>
  </div>

  <button class="recharge" id="rechargeBtn" onclick="recharge()">🔌 شحن الرصيد</button>
</div>

<script>
let balance = 100;
let currentBet = 10;
let mines = [];
let opened = 0;
let mineCount = 3;
let gameOver = false;

const gridEl = document.getElementById("grid");
const multEl = document.getElementById("mult");
const balanceEl = document.getElementById("balance");
const rechargeBtn = document.getElementById("rechargeBtn");

function startGame(){
  currentBet = +document.getElementById("bet").value;
  mineCount = +document.getElementById("mines").value;

  if(currentBet < 10){
    alert("أقل رهان 10 جنيه");
    return;
  }
  if(balance < currentBet){
    alert("رصيدك مش كفاية");
    rechargeBtn.style.display="block";
    return;
  }

  balance -= currentBet;
  updateBalance();

  gridEl.innerHTML="";
  mines=[];
  opened=0;
  gameOver=false;
  multEl.textContent="1.00x";

  while(mines.length < mineCount){
    let r = Math.floor(Math.random()*25);
    if(!mines.includes(r)) mines.push(r);
  }

  for(let i=0;i<25;i++){
    const cell=document.createElement("div");
    cell.className="cell";
    cell.onclick=()=>openCell(cell,i);
    gridEl.appendChild(cell);
  }
}

function openCell(cell,index){
  if(gameOver || cell.classList.contains("open")) return;
  cell.classList.add("open");

  if(mines.includes(index)){
    cell.classList.add("mine");
    cell.textContent="💣";
    revealMines();
    gameOver=true;
    checkBalance();
  }else{
    cell.classList.add("safe");
    cell.textContent="💎";
    opened++;
    updateMultiplier();
  }
}

function updateMultiplier(){
  let totalSafe = 25 - mineCount;
  let mult = 1 + (opened / totalSafe) * mineCount;
  multEl.textContent = mult.toFixed(2)+"x";
}

function cashOut(){
  if(gameOver || opened===0) return;
  let win = currentBet * parseFloat(multEl.textContent);
  balance += Math.floor(win);
  updateBalance();
  gameOver=true;
}

function revealMines(){
  document.querySelectorAll(".cell").forEach((c,i)=>{
    if(mines.includes(i)){
      c.classList.add("open","mine");
      c.textContent="💣";
    }
  });
}

function updateBalance(){
  balanceEl.textContent = balance;
}

function checkBalance(){
  if(balance < 10){
    rechargeBtn.style.display="block";
  }
}

function recharge(){
  balance = 100;
  updateBalance();
  rechargeBtn.style.display="none";
}
</script>

</body>
</html>
