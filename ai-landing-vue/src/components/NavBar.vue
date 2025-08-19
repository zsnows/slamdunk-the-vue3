<script setup>
import { ref } from 'vue'

const isMenuOpen = ref(false)
</script>

<template>
  <header class="navbar">
    <div class="container nav-inner">
      <div class="brand">
        <span class="logo-dot" />
        <span class="logo-text">AIsense</span>
      </div>
      <nav class="links">
        <a href="#features">功能</a>
        <a href="#demo">演示</a>
        <a href="#pricing">定价</a>
        <a href="#faq">FAQ</a>
      </nav>
      <div class="actions">
        <button class="ghost">登录</button>
        <button class="primary">免费开始</button>
        <button class="burger" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle Menu">☰</button>
      </div>
    </div>
    <div v-if="isMenuOpen" class="mobile">
      <a href="#features">功能</a>
      <a href="#demo">演示</a>
      <a href="#pricing">定价</a>
      <a href="#faq">FAQ</a>
    </div>
  </header>
</template>

<style scoped>
.navbar {
  position: sticky;
  top: 0;
  z-index: 50;
  backdrop-filter: blur(10px);
  background: rgba(11,16,32,0.6);
  border-bottom: 1px solid rgba(255,255,255,0.06);
}
.nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 64px;
}
.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 800;
}
.logo-dot {
  width: 12px;
  height: 12px;
  border-radius: 999px;
  background: linear-gradient(90deg, var(--primary), var(--accent));
  box-shadow: 0 0 16px rgba(138,107,255,0.7);
}
.logo-text { letter-spacing: 0.3px; }

.links { display: flex; gap: 20px; }
.links a { color: var(--muted); }
.links a:hover { color: var(--text); }

.actions { display: flex; gap: 10px; align-items: center; }
.burger { display: none; background: transparent; border: 1px solid rgba(255,255,255,0.14); }

@media (max-width: 900px) {
  .links { display: none; }
  .burger { display: inline-flex; }
  .mobile { display: grid; gap: 8px; padding: 12px 24px; }
  .mobile a { padding: 10px 0; border-top: 1px solid rgba(255,255,255,0.06); }
}
</style>

