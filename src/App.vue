<template>
  <h1>Task Tab</h1>
  <TabList />
</template>

<script>
import TabList from "./components/TabList.vue";

export default {
  name: "App",
  components: {
    TabList,
  },
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
