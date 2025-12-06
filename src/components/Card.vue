<script setup>
import { Icon } from "@iconify/vue";
defineProps(["imagem"]);
</script>

<template>
  <div class="card">
    <button><Icon icon="solar:heart-bold" width="24" height="24" /></button>
    <img :src="imagem" alt="Praia totalmente real" />
  </div>
</template>

<style scoped lang="scss">
.card {
  width: 21vw;
  height: 32vw;
  position: relative;
  margin: 1vw;
  img {
    border-radius: 10px;
    width: 100%;
    height: 100%;
  }

  button {
    position: absolute;
    right: 10px;
    background-color: transparent;
    border: none;
    color: rgb(240, 240, 240);
  }
}
</style>
