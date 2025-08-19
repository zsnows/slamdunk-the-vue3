<script setup>
</script>

<template>
  <footer class="footer">
    <div class="container foot-inner">
      <div class="left">
        <div class="brand">
          <span class="logo-dot" />
          <span class="logo-text">AIsense</span>
        </div>
        <p class="muted">© 2025 AIsense, Inc. 保留所有权利。</p>
      </div>
      <div class="right">
        <a href="#">隐私</a>
        <a href="#">条款</a>
        <a href="#">安全</a>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer { margin-top: 60px; border-top: 1px solid rgba(255,255,255,0.06); padding: 24px 0; }
.foot-inner { display: flex; justify-content: space-between; align-items: center; }
.brand { display: flex; align-items: center; gap: 10px; font-weight: 800; }
.logo-dot { width: 10px; height: 10px; border-radius: 999px; background: linear-gradient(90deg, var(--primary), var(--accent)); box-shadow: 0 0 12px rgba(138,107,255,0.6); }
.right { display: flex; gap: 16px; }
@media (max-width: 700px) { .foot-inner { flex-direction: column; gap: 10px; align-items: flex-start; } }
</style>

