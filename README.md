<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pour Nelyss ❤️</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  min-height: 100vh;
  background: linear-gradient(135deg,#18002d,#650b70,#e64b91);
  color: white;
  font-family: 'Segoe UI',sans-serif;
  padding: 25px 15px;
  text-align: center;
}

.container {
  max-width: 450px;
  margin: auto;
  padding: 25px 18px;
  border-radius: 25px;
  background: rgba(255,255,255,.12);
  border: 1px solid rgba(255,255,255,.25);
  box-shadow: 0 10px 35px #16002080;
}

h1 {
  color: #ffd6e9;
  margin-bottom: 12px;
}

.subtitle {
  margin-bottom: 20px;
  line-height: 1.6;
}

.video-box {
  width: 75%;
  max-width: 280px;
  margin: 20px auto;
  border: 3px solid #ffb6d5;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 0 25px #ff7eb5;
}

video {
  width: 100%;
  display: block;
  max-height: 350px;
  object-fit: cover;
  background: #190021;
}
button {
  background: linear-gradient(90deg,#ff4d91,#c026d3);
  border: none;
  color: white;
  padding: 15px 25px;
  border-radius: 30px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  margin: 15px 0;
}

.message {
  display: none;
  text-align: left;
  line-height: 1.8;
  margin-top: 20px;
  animation: reveal 1s ease;
}

.message p {
  margin-bottom: 15px;
}

.signature {
  text-align: center;
  color: #ffd6e9;
  font-weight: bold;
  font-size: 18px;
}

.heart {
  position: fixed;
  bottom: -30px;
  pointer-events: none;
  animation: float 6s linear forwards;
}

@keyframes float {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}

@keyframes reveal {
  from {opacity: 0; transform: translateY(20px);}
  to {opacity: 1; transform: translateY(0);}
}
</style>
</head>

<body>

<div class="container">

  <h1>Joyeux anniversaire ❤️</h1>

  <p class="subtitle">
    Le 31 décembre est un jour spécial...
    Parce que c'est le jour où une personne spéciale
    a vu le jour. 🥹
  </p>

  <div class="video-box">
    <video autoplay muted loop playsinline controls>
        <source src="c:\Users\LENOVO\Downloads\WhatsApp Video 2026-12-30 at 17.27.14.mp4" type="video/mp4" type="video/mp4">
        Ton navigateur ne peut pas lire cette vidéo.
    </video>

  </div>

  <p>Une petite attention pour toi... 💗</p>

  <button onclick="ouvrir()">
    Découvrir mon message ❤️
  </button>

  <div class="message" id="message">

    <p>❤️ Joyeux anniversaire à toi, ma douce ! 🥹❤️</p>

    <p>
    En ce jour si spécial, je tiens à te souhaiter
    tout le bonheur du monde. Que cette nouvelle
    année de ta vie soit remplie de joie, de réussite,
    de belles surprises et surtout de beaucoup de
    bénédictions. Que Dieu veille sur toi, guide chacun
    de tes pas et t'accorde tout ce que ton cœur désire.
    </p>

    <p>
    Même si c'est seulement maintenant que nous
    apprenons à nous connaître, j'espère sincèrement
    que demain, les choses seront encore plus belles
    entre nous. J'espère qu'avec le temps, nous
    apprendrons davantage l'un sur l'autre, que nous
    construirons de beaux souvenirs et que notre
    complicité grandira de jour en jour.
    </p>

    <p>
    Je ne prétends pas encore tout connaître de toi,
    mais j'ai envie de découvrir tes petites habitudes,
    tes qualités, tes rêves, tes joies et même ces
    petits détails qui font de toi une personne unique.
    </p>

    <p>
    Profite pleinement de ta journée, parce qu'elle
    est à toi. Sache que je te souhaite sincèrement
    le meilleur, aujourd'hui et pour tous les jours
    à venir.
    </p>

    <p>
    Encore joyeux anniversaire, ma Nelyss. ❤️🎂
    Que ce nouveau chapitre soit le début de
    merveilleuses choses pour toi…
    et peut-être aussi pour nous. 🥰
    </p>

    <div class="signature">
      Avec beaucoup de tendresse ❤️
    </div>

  </div>

  <p style="margin-top:25px;font-size:12px;">
    Une attention spéciale pour une personne spéciale ✨
  </p>

</div>
<main>
    <article class="letter">
          <div class="eyebrow">Une lettre rien que pour toi</div>
      <h1>Michelle</h1>
      <div class="signature">Avec beaucoup de tendresse,<br>quelqu'un qui pense à toi<span class="heart">♥</span><span> Signez ROY-TEDDY</span></div>
    </article>
  </main>


<script>
function ouvrir() {
  document.getElementById("message").style.display = "block";

  document.querySelector("button").style.display = "none";

  for(let i=0;i<30;i++) {
    setTimeout(() => {
      const heart = document.createElement("div");
      heart.className = "heart";
      heart.textContent = "❤️";
      heart.style.left = Math.random()*100+"vw";
      heart.style.fontSize = (15+Math.random()*20)+"px";

      document.body.appendChild(heart);

      setTimeout(()=>heart.remove(),6000);
    },i*150);
  }
}
</script>

</body>
</html>
