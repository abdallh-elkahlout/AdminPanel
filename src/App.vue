<template>
  <div class="drawer lg:drawer-open font-display">
    <input type="checkbox" id="my-drawer" class="drawer-toggle" />
    <!-- page content -->
    <div class="drawer-content flex flex-col">
      <navBar
        :isDark="isDark"
        @toggle-drawer="toggleDrawer"
        @toggle-theme="toggleTheme"
      />
      <main class="flex-1 p-6 bg-base-200 dark:bg-backgroundDark">
        <statsCards />
        <chart />
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-3">
          <recentOrder class="col-span-2" />
          <recentActivity />
        </div>
        <stackedBar  class="mt-6"/>
      </main>
    </div>
    <sideBar />
  </div>
</template>

<script setup>
import { ref, watchEffect } from "vue";
import navBar from "./components/navBar.vue";
import sideBar from "./components/sideBar.vue";
import statsCards from "./components/statsCards.vue";
import chart from "./components/charts.vue";
import recentOrder from "./components/recentOrder.vue";
import recentActivity from "./components/recentActivity.vue";
import stackedBar from "./components/stackedBar.vue";
// قراءة القيمة من localStorage قبل تهيئة isDark
// لضمان أن watchEffect يبدأ بالقيمة الصحيحة
const getInitialTheme = () => {
  const savedTheme = localStorage.getItem("theme");
  if (savedTheme) {
    return savedTheme === "dark";
  }
  const systemPrefersDark = window.matchMedia(
    "(prefers-color-scheme:dark)"
  ).matches;
  return systemPrefersDark;
};

const isDark = ref(getInitialTheme());
watchEffect(() => {
  const html = document.documentElement;
  if (isDark.value) {
    html.setAttribute("data-theme", "dark");
    localStorage.setItem("theme", "dark");
  } else {
    html.setAttribute("data-theme", "light");
    localStorage.setItem("theme", "light");
  }
});
const toggleTheme = () => {
  isDark.value = !isDark.value;
};
const toggleDrawer = () => {
  const drawer = document.getElementById("my-drawer");
  if (drawer) {
    drawer.checked = !drawer.checked;
  }
};
</script>

<style scoped></style>
