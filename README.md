<!DOCTYPE html>
<html>
<head>
<title>Tarot Reader</title>
<style>

body{
font-family: Arial;
text-align:center;
background:#111;
color:white;
}

button{
padding:15px 30px;
font-size:18px;
background:#6a0dad;
color:white;
border:none;
border-radius:10px;
margin-top:20px;
}

.card{
display:inline-block;
width:150px;
height:250px;
margin:20px;
background:#222;
border-radius:10px;
padding:10px;
}

</style>
</head>

<body>

<h1>Tarot Card Reader</h1>
<p>Click to draw 3 tarot cards</p>

<button onclick="drawCards()">Draw 3 Cards</button>

<div id="result"></div>

<script>

const tarot = [

"The Fool",
"The Magician",
"The High Priestess",
"The Empress",
"The Emperor",
"The Hierophant",
"The Lovers",
"The Chariot",
"Strength",
"The Hermit",
"Wheel of Fortune",
"Justice",
"The Hanged Man",
"Death",
"Temperance",
"The Devil",
"The Tower",
"The Star",
"The Moon",
"The Sun",
"Judgement",
"The World"

];

function drawCards(){

let shuffled = tarot.sort(()=>0.5 - Math.random());

let cards = shuffled.slice(0,3);

let html="";

for(let i=0;i<cards.length;i++){

html += "<div class='card'><h3>"+cards[i]+"</h3></div>";

}

document.getElementById("result").innerHTML = html;

}

</script>

</body>
</html>