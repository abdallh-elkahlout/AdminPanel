<template>
  <div
    class="card bg-base-100 shadow dark:bg-white/5 dark:backdrop-blur-md dark:[--webkitp-backdrop-filter:blur(10px)] dark:border-white/20"
  >
    <div class="card-body">
      <h2 class="card-title">Recent Activity</h2>
      <ul class="timeline timeline-vertical">
        <li
          v-for="(activity, index) in recentActivity"
          :key="index"
          class="text-gray-700 dark:text-gray-100"
        >
          <div
            :class="[
              index % 2 === 0
                ? 'timeline-start md:text-right'
                : 'timeline-end md:text-left',
              'timeline-box bg-white dark:bg-backgroundDark border border-gray-100 dark:border-white/20',
            ]"
          >
            <p class="font-semibold">{{ activity.type }}</p>
          </div>
          <div class="timeline-middle">
            <Icon
              icon="line-md:circle-filled-to-confirm-circle-filled-transition"
              class="w-5 h-5 text-primary"
            />
          </div>
          <hr class="bg-primary/40" />
        </li>
      </ul>
    </div>
  </div>
</template>
<script setup>
import { ref } from "vue";

const recentActivity = ref([
  {
    type: "User Login",
    time: "10:30Am",
    icon: "check",
  },
  {
    type: "New Order",
    time: "12:00Am",
    icon: "check",
  },
  {
    type: "User Update",
    time: "12:30Am",
    icon: "check",
  },
  {
    type: "User Update",
    time: "1:30Am",
    icon: "check",
  },
  {
    type: "User Update",
    time: "2:00Am",
    icon: "check",
  },
  {
    type: "User Update",
    time: "2:00Am",
    icon: "check",
  },
]);
</script>
