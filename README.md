
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para mi chinita ❤️</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Georgia, serif;
  color: white;
  text-align: center;
  background: linear-gradient(135deg,
    #18052f, #6b168a, #d34b9e, #260c55);
  background-size: 400% 400%;
  animation: fondo 12s ease infinite;
  overflow-x: hidden;
}

@keyframes fondo {
  0%,100% {background-position: 0% 50%;}
  50% {background-position: 100% 50%;}
}

header {
  padding: 65px 18px 35px;
}

h1 {
  font-size: 38px;
  color: #ffd1f0;
  text-shadow: 0 0 20px #ff8edb;
}

.subtitulo {
  margin-top: 15px;
  font-size: 18px;
}

.seccion {
  padding: 35px 20px;
  max-width: 700px;
  margin: auto;
}

img {
  width: 100%;
  max-width: 420px;
  border-radius: 22px;
  box-shadow: 0 0 25px #ff80d0;
  margin: 20px 0;
}

.tarjeta {
  background: rgba(255,255,255,0.12);
  border: 1px solid rgba(255,200,240,0.4);
  border-radius: 22px;
  padding: 28px;
  margin: 25px 0;
  backdrop-filter: blur(8px);
}

h2 {
  color: #ffc5eb;
  margin-bottom: 20px;
}

p {
  line-height: 1.8;
  font-size: 17px;
}

button {
  background: linear-gradient(45deg,#ff69b4,#a855f7);
  color: white;
  border: none;
  border-radius: 30px;
  padding: 15px 25px;
  font-size: 16px;
  margin: 20px 5px;
  cursor: pointer;
  box-shadow: 0 0 15px #ff8edb;
}

button:active {
  transform: scale(.95);
}

#carta {
  display: none;
  animation: aparecer 1s ease;
}

@keyframes aparecer {
  from {opacity: 0; transform: translateY(20px);}
  to {opacity: 1; transform: translateY(0);}
}

.corazon {
  position: fixed;
  bottom: -30px;
  color: #ffb5e5;
  animation: subir 7s linear infinite;
  pointer-events: none;
  z-index: 5;
}

@keyframes subir {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}

footer {
  padding: 35px 15px;
  color: #ffd5f1;
}
</style>
</head>

<body>

<header>
  <h1>Para mi chinita hermosa 💗</h1>
  <p class="subtitulo">
    Una pequeña parte de todo el amor que siento por ti...
  </p>
</header>

<section class="seccion">

  <img
  src="https://images.unsplash.com/photo-1490750967868-88aa4486c946?w=900"
  alt="Hermosas flores rosas">

  <div class="tarjeta">
    <h2>Mi niña preciosa 💕</h2>
    <p>
      No sé cómo explicarte lo mucho que significas
      para mí, pero quiero que sepas que desde que
      llegaste a mi vida, muchas cosas se volvieron
      más bonitas.
      <br><br>
      Eres esa personita que logra hacer especial
      hasta el día más normal.
    </p>
  </div>

  <div class="tarjeta">
    <h2>Si pudiera pedir un deseo... 🌙</h2>
    <p>
      Pediría seguir compartiendo momentos contigo,
      seguir viendo tu sonrisa, escuchando tu voz
      y construyendo recuerdos que algún día
      podamos mirar con una sonrisa.
      <br><br>
      No necesito un mundo perfecto,
      me basta con tenerte en mis días.
    </p>
  </div>

  <img
  src="https://images.unsplash.com/photo-1518199266791-5375a83190b7?w=900"
  alt="Corazón romántico">

  <div class="tarjeta">
    <h2>Una carta para ti 💌</h2>
    <p>Hay algo que quiero decirte...</p>

    <button onclick="abrirCarta()">
      Abrir mi cartita ❤️
    </button>

    <div id="carta">
      <br>
      <p>
        Mi chinita, mi flaquita, mi chaparrita:
        <br><br>
        Quiero que nunca dudes de lo importante
        que eres para mí. Me encanta tenerte
        en mi vida y poder llamarte mi niña.
        <br><br>
        No prometo ser perfecto, pero sí quiero
        aprender, mejorar y demostrarte con
        mis acciones cuánto te amo.
        <br><br>
        Gracias por existir, por compartir tu
        tiempo conmigo y por regalarme tantos
        momentos bonitos.
        <br><br>
        Si volviera a comenzar mi historia,
        volvería a querer encontrarte.
        <br><br>
        **Te amo muchísimo, mi niña.** ❤️
      </p>
    </div>
  </div>

  <div class="tarjeta">
    <h2>Mi último secreto... 🥺</h2>
    <p>
      Entre millones de estrellas, mi favorita
      siempre será la que ilumina mis días:
      tú.
    </p>

    <button onclick="sorpresa()">
      Toca aquí, mi amor 💗
    </button>

    <h2 id="final"></h2>
  </div>

</section>

<footer>
  Hecho con muchísimo amor para mi niña. 💜
  <br><br>
  Siempre tú, mi chinita. ❤️
</footer>

<script>
function abrirCarta() {
  document.getElementById("carta").style.display = "block";
}

function sorpresa() {
  document.getElementById("final").innerHTML =
    "¡TE AMO INFINITAMENTE, MI CHAPARRITA! 💗🌹✨";
}

function crearCorazon() {
  const corazon = document.createElement("div");
  corazon.className = "corazon";
  corazon.innerHTML = "♥";
  corazon.style.left = Math.random() * 100 + "vw";
  corazon.style.fontSize = (15 + Math.random() * 25) + "px";
  corazon.style.animationDuration = (5 + Math.random() * 5) + "s";

  document.body.appendChild(corazon);

  setTimeout(() => corazon.remove(), 10000);
}

setInterval(crearCorazon, 450);
</script>

</body>
</html>
