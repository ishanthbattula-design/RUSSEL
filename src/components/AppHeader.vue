
<script setup>
defineEmits(['home', 'about', 'editor'])
</script>

<template>
  <header class="header">
    <a href="#" class="logo" @click.prevent="$emit('home')">
      RUSSEL.
    </a>

    <nav>
      <button @click="$emit('home')">Home</button>
      <button @click="$emit('about')">About</button>
      <button class="nav-cta" @click="$emit('editor')">
        Open Editor
      </button>
    </nav>
  </header>
</template>

<style scoped>
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 22px 7%;
  background: #f1ebdd;
}

.logo {
  color: #263b2b;
  font-size: 1.8rem;
  font-weight: 800;
  text-decoration: none;
  letter-spacing: -1px;
}

nav {
  display: flex;
  align-items: center;
  gap: 18px;
}

nav button {
  background: transparent;
  border: none;
  color: #263b2b;
  font-size: 0.95rem;
  cursor: pointer;
}

nav button:hover {
  color: #66845b;
}

nav .nav-cta {
  background: #315d3b;
  color: white;
  padding: 12px 20px;
  border-radius: 25px;
  transition: 0.3s ease;
}

nav .nav-cta:hover {
  background: #66845b;
  transform: translateY(-2px);
}

@media (max-width: 600px) {
  .header {
    padding: 18px 5%;
    flex-wrap: wrap;
    gap: 15px;
  }

  nav {
    gap: 10px;
  }
}
</style>
