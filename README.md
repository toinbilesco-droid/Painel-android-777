<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TH7 Ultra Premium</title>

<style>
body{
    margin:0;
    font-family:Arial, sans-serif;
    background:#000;
    color:white;
    text-align:center;
}

.screen{
    display:none;
    padding:30px;
}

.active{
    display:block;
}

h1{
    color:gold;
    text-shadow:0 0 15px gold;
}

button{
    width:100%;
    padding:12px;
    margin-top:10px;
    border:none;
    border-radius:10px;
    font-size:16px;
    font-weight:bold;
    background:gold;
    cursor:pointer;
}

button:hover{
    background:#ffcc00;
}

input, select{
    width:100%;
    padding:12px;
    margin-top:10px;
    border-radius:10px;
    border:none;
}

.container{
    max-width:400px;
    margin:auto;
}

.result{
    margin-top:20px;
    text-align:left;
    white-space:pre-line;
}

.badge{
    background:gold;
    color:black;
    padding:5px 10px;
    border-radius:20px;
    display:inline-block;
    margin-bottom:10px;
    font-weight:bold;
}
</style>
</head>
<body>

<!-- SPLASH -->
<div id="splash" class="screen active">
    <h1>TH7</h1>
    <p>Ultra Premium</p>
</div>

<!-- LOGIN -->
<div id="login" class="screen">
    <div class="container">
        <h1>Login TH7</h1>
        <input type="text" id="user" placeholder="Usuário">
        <input type="password" id="pass" placeholder="Senha">
        <button onclick="entrar()">ENTRAR</button>
    </div>
</div>

<!-- ASSINATURA -->
<div id="assinatura" class="screen">
    <div class="container">
        <h1>Ativar Premium 👑</h1>
        <p>Assinatura mensal R$ 9,90</p>
        <button onclick="ativarPremium()">ATIVAR AGORA</button>
    </div>
</div>

<!-- APP -->
<div id="app" class="screen">
    <div class="container">
        <div class="badge">TH7 PREMIUM ATIVO</div>
        <h1>Gerador Inteligente</h1>

        <select id="nivel">
            <option value="iniciante">Iniciante</option>
            <option value="intermediario">Intermediário</option>
            <option value="pro">Pro Player</option>
        </select>

        <button onclick="gerar()">GERAR</button>
        <button onclick="salvar()">SALVAR CONFIG</button>
        <button onclick="copiar()">COPIAR</button>

        <div class="result" id="resultado"></div>
    </div>
</div>

<script>

let ultimaConfig = "";
let tentativas = 0;
let bloqueado = false;

/* Splash */
setTimeout(()=>{
    trocarTela("login");
},2000);

function trocarTela(id){
    document.querySelectorAll(".screen").forEach(s=>s.classList.remove("active"));
    document.getElementById(id).classList.add("active");
}

/* Detectar saída do app */
document.addEventListener("visibilitychange", function() {
    if (document.hidden) {
        alert("⚠ Segurança TH7 ativada!");
    }
});

/* Login seguro */
function entrar(){

    if(bloqueado){
        alert("⚠ Aguarde 30 segundos!");
        return;
    }

    let user = document.getElementById("user").value;
    let pass = document.getElementById("pass").value;

    if(user === "th7" && pass === "th7pro2026"){
        tentativas = 0;
        trocarTela("assinatura");
    } else {
        tentativas++;
        alert("❌ Login incorreto!");

        if(tentativas >= 3){
            bloqueado = true;
            alert("🚫 Bloqueado por 30 segundos.");

            setTimeout(()=>{
                bloqueado = false;
                tentativas = 0;
                alert("✅ Pode tentar novamente!");
            },30000);
        }
    }
}

/* Código VIP */
function ativarPremium(){
    let codigo = prompt("Digite o código secreto Premium:");

    if(codigo === "TH7VIP2026"){
        localStorage.setItem("premium","ativo");
        alert("👑 Premium Ativado!");
        trocarTela("app");
    } else {
        alert("❌ Código inválido!");
    }
}

/* Gerador */
function gerarValor(min,max){
    return Math.floor(Math.random()*(max-min+1))+min;
}

function detectarCelular(){
    let ua = navigator.userAgent;

    if(ua.includes("SM-A107M")) return "fraco";
    if(ua.includes("SM-")) return "medio";
    return "forte";
}

function gerar(){

let nivel = document.getElementById("nivel").value;
let tipoCelular = detectarCelular();

let geral, redDot, x2, x4, awm, dpi;

if(nivel === "iniciante"){
    geral = gerarValor(80,140);
    redDot = gerarValor(80,140);
    x2 = gerarValor(70,130);
    x4 = gerarValor(60,120);
    awm = gerarValor(50,110);
}

if(nivel === "intermediario"){
    geral = gerarValor(120,180);
    redDot = gerarValor(110,170);
    x2 = gerarValor(100,160);
    x4 = gerarValor(90,150);
    awm = gerarValor(80,140);
}

if(nivel === "pro"){
    geral = gerarValor(160,200);
    redDot = gerarValor(150,200);
    x2 = gerarValor(140,190);
    x4 = gerarValor(130,180);
    awm = gerarValor(120,170);
}

if(tipoCelular === "fraco") dpi = gerarValor(400,600);
if(tipoCelular === "medio") dpi = gerarValor(500,800);
if(tipoCelular === "forte") dpi = gerarValor(700,1000);

ultimaConfig =
`🎯 TH7 ULTRA CONFIG

Geral: ${geral}
Red Dot: ${redDot}
Mira 2x: ${x2}
Mira 4x: ${x4}
AWM: ${awm}
DPI: ${dpi}`;

document.getElementById("resultado").innerText = ultimaConfig;
}

function salvar(){
    if(ultimaConfig !== ""){
        localStorage.setItem("th7Config", ultimaConfig);
        alert("Config salva!");
    }
}

function copiar(){
    if(ultimaConfig !== ""){
        navigator.clipboard.writeText(ultimaConfig);
        alert("Copiado!");
    }
}

</script>

</body>
</html>
