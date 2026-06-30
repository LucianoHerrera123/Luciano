<template>
  <section id="socios" class="socios">
    <h2>Hacete Socio de River Plate 🤍❤️</h2>

    <p>
      Formá parte del club más grande de Argentina y disfrutá de todos los beneficios.
    </p>

    <a
      href="https://riverid.cariverplate.com.ar/"
      target="_blank"
      class="btn-socio"
    >
      Hacete Socio
    </a>
  </section>
</template>

<script>
export default {
  name: "SociosComponent"
}
</script>

<style scoped>
.socios {
  text-align: center;
  padding: 60px 20px;
  background: white;
}

.socios h2 {
  color: #b30000;
  margin-bottom: 20px;
}

.socios p {
  margin-bottom: 25px;
  font-size: 18px;
}

.btn-socio {
  background: #b30000;
  color: white;
  padding: 12px 25px;
  border-radius: 30px;
  text-decoration: none;
  font-weight: bold;
  transition: 0.3s;
}

.btn-socio:hover {
  background: #800000;
}
</style>