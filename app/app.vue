<template>
  <main class="home">
    <h1 class="title">Morii</h1>
    <p class="subtitle">a life in progress</p>
    <NuxtLink class="about-link" to="/about">About</NuxtLink>
  </main>
</template>

<style scoped>
.home {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: #0b1020;
  color: #f5f5f5;
  text-align: center;
  padding: 24px;
}

.title {
  font-size: 56px;
  font-weight: 600;
  letter-spacing: 0.04em;
  margin: 0;
}

.subtitle {
  margin-top: 16px;
  font-size: 18px;
  color: rgba(255, 255, 255, 0.72);
}

.about-link {
  margin-top: 24px;
  color: #ffffff;
  text-decoration: none;
  font-size: 15px;
  letter-spacing: 0.02em;
  border-bottom: 1px solid rgba(255, 255, 255, 0.35);
  padding-bottom: 2px;
}

.about-link:hover {
  border-bottom-color: rgba(255, 255, 255, 0.75);
}
</style>