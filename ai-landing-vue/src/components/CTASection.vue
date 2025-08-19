<script setup>
</script>

<template>
  <div class="cta-wrap card">
    <div class="content">
      <h2>用 AI 提升 10x 工作效率</h2>
      <p class="muted">立即开始，几分钟内搭建你的第一个智能应用。</p>
    </div>
    <div class="actions">
      <button class="primary">免费注册</button>
      <button class="ghost">联系我们</button>
    </div>
  </div>
  
</template>

<style scoped>
.cta-wrap { display: grid; grid-template-columns: 1fr auto; gap: 20px; padding: 20px; align-items: center; }
.actions { display: flex; gap: 12px; }
@media (max-width: 700px) { .cta-wrap { grid-template-columns: 1fr; } }
</style>

