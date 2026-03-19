<template>
  <div>
    <NavBar />
    <div class="main-content">
      <RouterView />
    </div>
  </div>
</template>

<script setup>
import { RouterView } from "vue-router";
import NavBar from "./components/NavBar.vue";

</script>

<style lang="scss" scoped>
.main-content {
  padding-top: 100px;
}
</style>