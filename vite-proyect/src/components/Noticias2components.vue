<template>
  <section id="noticias" class="noticias">

    <h2>Enterate de todo el mundo Riverplatense 🤍❤️</h2>

    <div class="contenedor">

      <div class="card" v-for="(noticia, index) in noticias" :key="index">
        <img :src="noticia.img" />
        <h3>{{ noticia.titulo }}</h3>
        <p>{{ noticia.descripcion }}</p>
        <button @click="verMas(noticia.link)">Ver más</button>
      </div>

    </div>

  </section>
</template>

<script>
export default {
  name: "Noticias2Components",
  data() {
    return {
      noticias: [
    {
        titulo: "El millonario pasó a la final del Torneo Apertura",
        descripcion: "Se metió entre los mejores del torneo dejando a Rosario Central en el camino.",
        img: "https://s.yimg.com/ny/api/res/1.2/g4NMK4nASCG8Bxj_CpVw2Q--/YXBwaWQ9aGlnaGxhbmRlcjt3PTE1MzY7aD0xMTE2O2NmPXdlYnA-/https://media.zenfs.com/es/lanacion.com.ar/afdd0ed3db799ec37152e90991ef13f8",
        link: "https://www.clarin.com/deportes/river-final-torneo-apertura-gano-rosario-central-penal-colidio-clima-caliente-insultos-di-maria_0_p9riFsGtCA.html"
      },
      {
        titulo: "Mala racha de lesiones",
        descripcion: "Una mala racha de lesiones complica el camino hacia el campeonato.",
        img: "https://image-service.onefootball.com/transform?w=280&h=187&dpr=2&image=https%3A%2F%2Fgambetalp.com%2Fwp-content%2Fuploads%2F2026%2F05%2FFhp5Ao0g3_720x0__1.jpg",
        link: "https://riverdesdelatribuna.com.ar/futbol-profesional/la-mala-racha-de-driussi-parte-medico-racha-de-lesiones-y-su-descargo-en-redes/"
      },
      {
        titulo: "Fiesta en el Monumental",
        descripcion: "Los hinchas superaron los 250.000 riverplatenses en tiempo récord.",
        img: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTuUkfiSyu0Y-XyuANYdttXU0fp3w0_r5FGZQ&s",
        link: "https://soydelmillo.com/river-en-la-liga/2026/05/18/river-finalista-claves-pase-final-monumental/"
      },
      {
        titulo: "¡¡¡Otamendi es nuevo jugador de River!!!",
        descripcion: "Enterate más sobre la llegada del campeón del mundo.",
        img: "https://i.ytimg.com/vi/9y6csdvX4DM/hq720.jpg",
        link: "https://lapaginamillonaria.com/mercado-de-pases/oficial-nicolas-otamendi-firmo-su-contrato-y-es-nuevo-refuerzo-de-river"
      },
      {
        titulo: "Eduardo Coudet prepara cambios tácticos en el equipo",
        descripcion: "El chacho le mete con todo en este mercado de pases para el segundo semestre",
        img: "https://fotos.perfil.com/2026/03/06/trim/720/410/eduardo-coudet-2197861.jpg",
        link: "https://lapaginamillonaria.com/river-plate/analisis-los-primeros-cambios-tacticos-del-nuevo-river-de-chacho-coudet"
      },
      {
        titulo: "River rompe récord de socios",
        descripcion: "El club alcanzó una cifra histórica de socios activos.",
        img: "https://www.ole.com.ar/2023/11/23/fevGivV8v_1200x630__1.jpg",
        link: "https://tntsports.com.ar/internacional/por-tercer-ano-consecutivo-increible-record-internacional-volvio-romper-river-20251226-0017.html"
      },
      {
        titulo: "¿Viene Almada?",
        descripcion: "¡La dirigencia planea ofertar por Thiago Almada 20 MILLONES USD!.",
        img: "data:image/jpeg;base64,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",
        link: "https://soydelmillo.com/mercado-de-pases/2026/06/12/situacion-confirmada-de-almada-tras-una-reunion-clave-con-river-post-mundial/"
      },
      {
        titulo: "La Reserva pisa fuerte",
        descripcion: "Los juveniles de River siguen demostrando gran nivel.",
        img: "https://media.lapaginamillonaria.com/wp-content/uploads/sites/15/2025/11/27175013/formacion-reserva-river-boca-740x416.webp",
        link: "https://lapaginamillonaria.com/tema/division-reserva"
      },
      {
        titulo: "La camiseta nueva de RIVER PLATE 125 AÑOS",
        descripcion: "La nueva camiseta de River rompió récords de ventas.",
        img: "https://www.ole.com.ar/2026/05/25/98JXBd26U_1290x760__2.jpg",
        link: "https://lapaginamillonaria.com/copa-sudamericana/river-estrenara-su-nueva-camiseta-por-los-125-anos-del-club-ante-blooming-con-un-detalle-particular"
      },
       {
        titulo: "¿Limpieza en el plantel?",
        descripcion: "El C.T planea una limpieza en el plantel",
        img: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRxLjHJGcfnqu57W9WfbPxc_no_czN1TvIrww&s",
        link: "https://www.ole.com.ar/river-plate/river-coudet-limpieza-kendry-paez-vina-mundial_0_754PhqBxqD.html"
       },
    ]}
},
  methods: {
     verMas(link) {
    window.open(link, "_blank");
  }
  }
}
</script>

<style scoped>
.noticias {
  padding: 60px 40px;
  text-align: center;
  position: relative;
  overflow: hidden;
  background: #ececec;
  min-height: 100vh;
}

/* Franja roja diagonal */
.noticias::before {
  content: "";
  position: absolute;
  top: -200px;
  left: 50%;
  transform: translateX(-50%) rotate(30deg);
  width: 350px;
  height: 180%;
  background: #ff002b;
  z-index: 0;
}

/* Todo el contenido arriba del fondo */
.noticias * {
  position: relative;
  z-index: 1;
}

.noticias h2 {
  color: black;
  margin-bottom: 40px;
  font-size: 32px;
  font-weight: bold;
}

/* GRID */
.contenedor {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 30px;
}

/* CARD */
.card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 8px 25px rgba(0,0,0,0.15);
  transition: all 0.4s ease;
  position: relative;
}

/* HOVER */
.card:hover {
  transform: translateY(-10px) scale(1.02);
  box-shadow: 0 12px 35px rgba(0,0,0,0.25);
}

/* IMAGEN */
.card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.card:hover img {
  transform: scale(1.1);
}

/* TEXTO */
.card h3 {
  margin: 15px 10px 5px;
  font-size: 18px;
  color: #111;
}

.card p {
  font-size: 14px;
  color: #555;
  padding: 0 10px;
}

/* BOTÓN */
.card button {
  margin: 15px;
  background: linear-gradient(135deg, #d90429, #a6031d);
  color: white;
  border: none;
  padding: 10px 18px;
  border-radius: 25px;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.3s ease;
}

.card button:hover {
  background: black;
  transform: scale(1.05);
}

/* BORDE ROJO */
.card::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  width: 6px;
  height: 100%;
  background: #d90429;
  border-radius: 16px 0 0 16px;
}
</style>