<script setup>
  import { Icon } from "@iconify/vue";
  import { ref } from "vue";
  defineProps(["imagem"]);

  const like = ref(false);

</script>

<template>
  <div class="card">
      <button @click="like = !like">
          <Icon v-if="!like" icon="ri:heart-line" width="24" height="24" />
          <Icon v-else icon="mdi:heart" width="24" height="24"  style="color: #f00" />
      </button>
      <img :src="imagem" alt="Praia totalmente real">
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
      object-fit: cover;
      overflow: hidden;
  }

  button {
      position: absolute;
      right: 10px;
      background-color: transparent;
      border: none;
      color: rgb(240, 240, 240);
  }
}

@media screen and (max-width: 768px) {
  .card {
      width: 45vw;
      height: 64vw;
  }
}
</style>