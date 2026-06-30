<template>
  <div>

    <!-- NAVBAR -->
    <NavbarRiver />

    <!-- HERO -->
    <section class="inicio">

      <div class="hero-content">

        <span class="badge">
          ⚪ River Plate • El Más Grande 🔴
        </span>

        <h1>
          Bienvenido a <span>RiverLH</span>
        </h1>

        <p>
          Viví toda la pasión del Más Grande de América.
          Noticias, socios, momentos históricos y toda la actualidad millonaria.
        </p>

        <div class="botones">
          <button
            class="btn-principal"
            @click="irANoticias"
          >
            Ver Noticias
          </button>
        </div>

      </div>

    </section>

    <!-- SECCIÓN DESTACADA -->
    <section class="destacado">
      <div class="texto">

        <h2>El Monumental avanza</h2>

        <p>
          Noticia destacada en los últimos años,
          comienzan las obras para la ampliación
          de nuestra CASA 😍
        </p>

        <a
          href="https://www.youtube.com/@ObrasMonumental"
          target="_blank"
          rel="noopener noreferrer"
          class="btn-obras"
        >
          Leer más
        </a>

      </div>
    </section>

    <!-- NOTICIAS -->
    <Noticias2Components />

    <!-- SOCIOS -->
    <Socios />

    <!-- FOOTER -->
    <footer class="footer">
      © 2026 RiverLH - El Más Grande de América
    </footer>

  </div>
</template>

<script>
import NavbarRiver from "./components/navbar.vue"
import Noticias2Components from "./components/Noticias2Components.vue"
import Socios from "./components/Socios.vue"

export default {
  components: {
    NavbarRiver,
    Noticias2Components,
    Socios
  },

  methods: {
    irANoticias() {
      const sec = document.getElementById("noticias")

      if (sec) {
        sec.scrollIntoView({
          behavior: "smooth"
        })
      }
    }
  }
}
</script>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: white;
  color: black;
}

/* HERO */
.inicio {
  height: 92vh;

  background:
    linear-gradient(
      120deg,
      #ececec 40%,
      #ff002b 40%,
      #ff002b 60%,
      #ececec 60%
    );

  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  overflow: hidden;
}

/* EFECTOS DE FONDO */
.inicio::before {
  content: "";
  position: absolute;
  width: 500px;
  height: 500px;
  background: rgba(255,255,255,0.2);
  filter: blur(100px);
  border-radius: 50%;
  top: -100px;
  left: -100px;
}

.inicio::after {
  content: "";
  position: absolute;
  width: 400px;
  height: 400px;
  background: rgba(255,255,255,0.15);
  filter: blur(100px);
  border-radius: 50%;
  bottom: -100px;
  right: -100px;
}

/* HERO BOX */
.hero-content {
  position: relative;
  z-index: 2;

  background: rgba(255,255,255,0.18);
  backdrop-filter: blur(15px);

  border: 1px solid rgba(255,255,255,0.25);
  border-radius: 30px;

  padding: 50px;
  max-width: 720px;
  text-align: center;

  box-shadow: 0 20px 50px rgba(0,0,0,0.18);
}

/* BADGE */
.badge {
  display: inline-block;
  background: rgba(255,255,255,0.8);
  padding: 8px 18px;
  border-radius: 999px;
  font-size: 14px;
  font-weight: bold;
  margin-bottom: 20px;
}

/* TITULO HERO */
.hero-content h1 {
  font-size: 68px;
  margin: 0;
  line-height: 1.1;
  font-weight: 900;
  color: black;
}

.hero-content h1 span {
  color: #d90429;
}

/* TEXTO HERO */
.hero-content p {
  font-size: 22px;
  color: #333;
  line-height: 1.7;
  margin: 25px 0;
}

/* BOTONES */
.botones {
  display: flex;
  justify-content: center;
  align-items: center;
}

.botones button {
  border: none;
  cursor: pointer;
  transition: 0.3s;
  font-size: 16px;
  font-weight: bold;
}

/* BOTON ROJO */
.btn-principal {
  background: linear-gradient(
    135deg,
    #d90429,
    #a6031d
  );

  color: white;
  padding: 15px 35px;
  border-radius: 50px;
  box-shadow: 0 8px 20px rgba(217,4,41,0.35);
}

.btn-principal:hover {
  transform: translateY(-5px);
}

/* DESTACADO */
.destacado {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 550px;
  padding: 80px 60px;

  background:
    linear-gradient(
      rgba(0,0,0,0.45),
      rgba(0,0,0,0.45)
    ),
    url("https://cloudfront-us-east-1.images.arcpublishing.com/infobae/VWIAVMURNZHDBM7LUYNBZC5LAA.jpg");

  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.texto {
  background: rgba(255,255,255,0.9);
  padding: 35px;
  border-radius: 20px;
  max-width: 550px;
  text-align: center;
  box-shadow: 0 10px 30px rgba(0,0,0,0.25);
}

.texto h2 {
  color: black;
  font-size: 42px;
  margin-bottom: 15px;
}

.texto p {
  color: #333;
  font-size: 18px;
  line-height: 1.6;
  margin-bottom: 20px;
}

.btn-obras {
  background: #ee122a;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 25px;
  cursor: pointer;
  font-weight: bold;
  text-decoration: none;
  display: inline-block;
  transition: 0.3s;
}

.btn-obras:hover {
  background: black;
}

/* FOOTER */
.footer {
  background: black;
  color: white;
  text-align: center;
  padding: 25px;
  border-top: 4px solid #ee122a;
}

/* RESPONSIVE */
@media(max-width: 768px) {

  .hero-content {
    width: 90%;
    padding: 35px 25px;
  }

  .hero-content h1 {
    font-size: 46px;
  }

  .hero-content p {
    font-size: 18px;
  }
}

html {
  scroll-behavior: smooth;
}
</style>