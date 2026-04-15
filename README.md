<!DOCTYPE html>
<html>
<head>
  <title>Rabbit Game 🐰🥕</title>
  <style>
    body {
      text-align: center;
      font-family: Arial;
      background: linear-gradient(#d4ffd4, #ffffff);
    }

    h1 { margin-top: 20px; }

    #game {
      margin-top: 30px;
    }

    #rabbit {
      width: 120px;
      position: relative;
      transition: 0.5s;
    }

    #carrot {
      width: 80px;
      position: relative;
      left: 100px;
    }

    button {
      padding: 10px 15px;
      margin: 8px;
      border-radius: 10px;
      border: none;
      background: #4CAF50;
      color: white;
      cursor: pointer;
    }

    button:hover {
      background: #45a049;
    }

  </style>
</head>

<body>

<h1>🐰 Rabbit Quiz Game</h1>
<p>Jawab betul → rabbit makan carrot 🥕</p>

<div id="game">
  <img id="rabbit" src="https://i.imgur.com/8Qf6KQp.png">
  <img id="carrot" src="https://i.imgur.com/3o8XKZB.png">
</div>

<h2 id="question"></h2>
<div id="answers"></div>
<h3 id="score"></h3>

<!-- SOUND -->
<audio id="correctSound" src="https://assets.mixkit.co/sfx/preview/mixkit-game-bonus-reached-2065.mp3"></audio>
<audio id="wrongSound" src="https://assets.mixkit.co/sfx/preview/mixkit-wrong-answer-fail-notification-946.mp3"></audio>

<script>

let quiz = [
{q:"Apa maksud kurikulum?",a:["Rancangan pendidikan","Game","Makanan","Sukan"],correct:0},
{q:"Pendekatan pelajar fokus kepada?",a:["Guru","Minat pelajar","Exam","Nota"],correct:1},
{q:"Behaviorism guna?",a:["Ganjaran","Mimpi","Tidur","Nasib"],correct:0},
{q:"Model Tyler ada berapa soalan?",a:["4","2","6","8"],correct:0},
{q:"Domain afektif ialah?",a:["Emosi","Fizikal","Makan","Main"],correct:0}
];

quiz = quiz.sort(()=>Math.random()-0.5);

let current = 0;
let score = 0;

function loadQuestion(){
  let q = quiz[current];
  document.getElementById("question").innerText = q.q;

  let html="";
  q.a.forEach((ans,i)=>{
    html+=`<button onclick="check(${i})">${ans}</button>`;
  });

  document.getElementById("answers").innerHTML=html;
}

function check(i){

  if(i===quiz[current].correct){

    score++;

    // SOUND BETUL
    document.getElementById("correctSound").play();

    // ANIMATION GERAK
    document.getElementById("rabbit").style.left = "100px";

    setTimeout(()=>{
      document.getElementById("rabbit").style.left = "0px";
    },500);

  }else{
    document.getElementById("wrongSound").play();
  }

  current++;

  if(current<quiz.length){
    setTimeout(loadQuestion,700);
  }else{
    document.body.innerHTML=`
      <h1>🎉 Tamat!</h1>
      <h2>Score: ${score}/${quiz.length}</h2>
      <p>🐰 Rabbit dah kenyang!</p>
    `;
  }
}

loadQuestion();

</script>

</body>
</html>
