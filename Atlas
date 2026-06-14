<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ATLAS PRIME</title>

<style>
body{
    margin:0;
    font-family:Arial,sans-serif;
    background:#f4f4f4;
    color:#111;
}

header{
    background:#111;
    color:white;
    padding:20px;
}

.logo{
    width:80px;
    height:80px;
    border:4px solid white;
    border-radius:50%;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:40px;
    font-weight:bold;
}

.card{
    background:white;
    margin:15px;
    padding:20px;
    border-radius:15px;
    box-shadow:0 2px 8px rgba(0,0,0,.1);
}

input{
    width:100%;
    padding:12px;
    box-sizing:border-box;
}

button{
    margin-top:10px;
    padding:12px;
    width:100%;
    border:none;
    border-radius:10px;
    background:#111;
    color:white;
}

.menu{
    position:fixed;
    bottom:0;
    left:0;
    right:0;
    background:white;
    border-top:1px solid #ddd;
    display:flex;
    justify-content:space-around;
    padding:12px;
}
</style>
</head>

<body>

<header>
<div class="logo">A</div>
<h1>ATLAS PRIME</h1>
<p>AI Business Assistant</p>
</header>

<div class="card">
<h2>Dashboard</h2>
<p>Status: ONLINE</p>
<p>Agenci aktywni: 4</p>
</div>

<div class="card">
<h2>ATLAS Chat</h2>

<input
id="question"
placeholder="Napisz pytanie">

<button onclick="askAtlas()">
Zapytaj ATLAS
</button>

<p id="answer"></p>
</div>

<div class="card">
<h2>Projekty</h2>
<p>Brak projektów</p>
</div>

<div class="card">
<h2>Inwestycje</h2>
<p>Kapitał początkowy: 10–50 zł</p>
</div>

<div class="menu">
🏠
🤖
📂
📈
⚙️
</div>

<script>
function askAtlas(){

const q =
document.getElementById(
"question"
).value;

document.getElementById(
"answer"
).innerHTML =
"ATLAS analizuje: " + q;

}
</script>

</body>
</html>
