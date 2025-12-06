<script setup>
import { ref } from "vue";
import Card from "./Card.vue";
import axios from "axios";

const fotos = ref([]);

async function carregarImagens() {
  const res = await axios.get("https://picsum.photos/v2/list?page=2&limit=20");

  fotos.value = res.data;

  console.log(res);
}

carregarImagens();
</script>

<template>
  <section>
    <h2>Inspire-se</h2>
    <section class="biblioteca">
      <Card v-for="img in fotos" :imagem="img.download_url" />
    </section>
  </section>
</template>

<style scoped lang="scss">
h2 {
  margin: 2vw;
  font-size: 2rem;
}
.biblioteca {
  display: flex;
  flex-wrap: wrap;
  margin-left: 2vw;
}
</style>
