<script setup>
const tiers = [
  { name: 'Free', price: '¥0', desc: '适合个人试用', features: ['每月 1k 次调用', '社区支持', '基础连接器'] },
  { name: 'Pro', price: '¥99', desc: '适合小团队', features: ['每月 100k 次调用', '优先支持', '高级连接器', '自定义域名'] },
  { name: 'Enterprise', price: '联系销售', desc: '企业级能力', features: ['无限调用', 'SLA 与合规', '私有化部署', '专属成功团队'] },
]
</script>

<template>
  <div id="pricing" class="tiers">
    <div v-for="t in tiers" :key="t.name" class="card tier">
      <div class="head">
        <h3>{{ t.name }}</h3>
        <div class="price">{{ t.price }} <span v-if="t.name==='Pro'" class="pill" style="margin-left:8px;">热门</span></div>
        <p class="muted">{{ t.desc }}</p>
      </div>
      <ul>
        <li v-for="f in t.features" :key="f">✔ {{ f }}</li>
      </ul>
      <button class="primary" style="margin-top: 10px;">开始使用</button>
    </div>
  </div>
  
</template>

<style scoped>
.tiers { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
.tier { padding: 16px; display: flex; flex-direction: column; }
.head .price { font-size: 1.5rem; margin: 6px 0; }
ul { list-style: none; padding: 0; margin: 0; display: grid; gap: 6px; }
li { color: var(--muted); }
@media (max-width: 900px) { .tiers { grid-template-columns: 1fr; } }
</style>

