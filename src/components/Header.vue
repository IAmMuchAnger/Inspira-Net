<script setup>
import { Icon } from "@iconify/vue";
</script>

<template>
  <header>
    <div>
      <img src="../assets/logo.png" alt="" />
      <h1>Inspira <span>Net</span></h1>
    </div>
    <nav>
      <ul>
        <li>
          <a href=""
            ><Icon icon="mingcute:search-fill" width="24" height="24"
          /></a>
        </li>
        <li>
          <a href=""><Icon icon="ic:round-home" width="24" height="24" /></a>
        </li>
        <li>
          <a href=""
            ><Icon icon="solar:gallery-bold" width="24" height="24"
          /></a>
        </li>
        <li>
          <a href=""><Icon icon="solar:heart-bold" width="24" height="24" /></a>
        </li>
        <li>
          <a href=""><Icon icon="ph:user-fill" width="24" height="24" /></a>
        </li>
      </ul>
    </nav>
  </header>
</template>

<style scoped lang="scss">
header {
  background-color: rgb(251, 240, 255);
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 2vw;
  ul,
  div {
    display: flex;
    align-items: center;
    list-style: none;
    gap: 2vw;
    span {
      color: crimson;
    }
  }
  a {
    text-decoration: none;
    color: #000;
  }
}

@media screen and (max-width: 768px) {
  header,
  div {
    flex-direction: column;
    ul {
      padding-top: 2vh;
    }
  }
}
</style>
