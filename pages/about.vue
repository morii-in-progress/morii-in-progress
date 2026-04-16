<template>
  <main class="about">
    <section class="about-content">
      <h1 class="title">About</h1>
      <p class="subtitle">a life in progress</p>
      <p class="description">
        I am building this personal website as a living notebook to document my life, share
        thoughts, and track the work I create along the way.
      </p>
    </section>
  </main>
</template>

<script setup>
useHead({
  title: "About"
});
</script>

<style scoped>
.about {
  min-height: 100vh;
  display: grid;
  place-items: center;
  background: #0b1020;
  color: #ffffff;
  padding: 24px;
}

.about-content {
  max-width: 640px;
  text-align: center;
}

.title {
  margin: 0;
  font-size: 44px;
  font-weight: 600;
  letter-spacing: 0.03em;
}

.subtitle {
  margin: 12px 0 0;
  font-size: 18px;
  color: rgba(255, 255, 255, 0.72);
}

.description {
  margin: 24px 0 0;
  font-size: 17px;
  line-height: 1.8;
  color: rgba(255, 255, 255, 0.9);
}
</style>
