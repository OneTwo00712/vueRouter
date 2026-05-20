<template>
  <h1>Jobs Label</h1>
  <div v-for="job in jobs" :key="job.id">
    <router-link :to="{ name: 'jobsdetail', params: { id: job.id } }">
      <h2>{{ job.title }}</h2>
    </router-link>
  </div>
</template>

<script>
export default {
  data() {
    return {
      jobs: [
        { id: 1, title: "general manager", detail: "head coach" },
        { id: 2, title: "general Workers", detail: "Second coach" },
        { id: 3, title: "general Writers", detail: "third coach" },
      ],
    };
  },
};
</script>

<style></style>
