<template>
  <header id="inicio" class="header">
    <h1>Bienvenido a </h1>
    <p>El más grande de Argentina ⚪🔴</p>
  </header>
</template>

<script>
export default {
  name: "HeaderComponent"
}
</script>

<style scoped>
.header {
  background: linear-gradient(white, red);
  text-align: center;
  padding: 60px 20px;
}

h1 {
  margin: 0;
  font-size: 40px;
}

p {
  font-size: 18px;
}
</style>