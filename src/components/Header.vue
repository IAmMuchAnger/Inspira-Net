<script setup>
  import { Icon } from "@iconify/vue"
  import { ref } from "vue";


  const mode = ref(false);
</script>

<template>
  <header>
      <div>
          <img src="../assets/logo.png" alt="">
          <h1>Inspira <span>Net</span></h1>
      </div>
      <nav>
          <ul>
              <button id="theme-switch" @click="mode = !mode">
                  <Icon v-if="!mode" icon="solar:moon-bold" width="24" height="24" />
                  <Icon v-else icon="ri:sun-fill" width="24" height="24" />
              </button>
              <li><a href=""><Icon icon="mingcute:search-fill" width="24" height="24" /></a></li>
              <li><a href=""><Icon icon="ic:round-home" width="24" height="24" /></a></li>
              <li><a href=""><Icon icon="solar:gallery-bold" width="24" height="24" /></a></li>
              <li><a href=""><Icon icon="solar:heart-bold" width="24" height="24" /></a></li>
              <li><a href=""><Icon icon="ph:user-fill" width="24" height="24" /></a></li>
          </ul>
      </nav>
  </header>
</template>

<style scoped lang="scss">
  header {
      background-color: var(--background-header);;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 2vw;
      color: var(--cor-texto);
      ul, div {
          display: flex;
          align-items: center;
          list-style: none;
          gap: 2vw;
          span {
              color: var(--destaque-texto);
          }
          button {
              background-color: transparent;
              border: none;
              color: var(--cor-texto);
              :hover {
                  cursor: pointer;
              }
          }
      }
      a {
          text-decoration: none;
          color: var(--cor-texto);
      }
  }

  @media screen and (max-width: 768px) {
      header, div {
          flex-direction: column;
          ul {
              padding-top: 2vh;
          }
      }
  }
</style>