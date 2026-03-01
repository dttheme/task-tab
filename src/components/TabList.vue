<template>
  <div class="tab-list">
    <TabDetail @click="setActive()" />
  </div>
</template>

<script>
import TabDetail from "./TabDetail.vue";
import { reactive } from "vue";

export const tabListState = reactive({
  activeIndex: 0,
  activeList: [],
});

export const setActive = (index) => {
  tabListState.activeIndex = index;
};

export default {
  name: "TabList",
  components: {
    TabDetail,
  },
};
</script>

<style scoped>
.tab-list {
  border: 1px solid #ccc;
  background: #eee;
}
</style>
