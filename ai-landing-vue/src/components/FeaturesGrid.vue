<script setup>
const features = [
  { title: '多模态', desc: '文本、图片、音频与结构化数据统一处理', icon: '✨' },
  { title: '可视化流程', desc: '拖拽式编辑器，组件化拼装智能流程', icon: '🧩' },
  { title: '知识库', desc: '内置向量与检索，企业级权限与审计', icon: '📚' },
  { title: '连接器', desc: '200+ 常用 SaaS、数据库与云服务集成', icon: '🔌' },
  { title: '可观测', desc: '全链路日志与指标，提示评测与回放', icon: '📈' },
  { title: '部署', desc: '一键发布 API、小部件与嵌入式 Chat', icon: '🚀' },
]
</script>

<template>
  <div id="features" class="grid">
    <div v-for="f in features" :key="f.title" class="card item">
      <div class="icon">{{ f.icon }}</div>
      <h3>{{ f.title }}</h3>
      <p class="muted">{{ f.desc }}</p>
    </div>
  </div>
  <div class="note muted">企业级安全：SOC2 / ISO27001 / 数据加密 / 细粒度权限</div>
  
</template>

<style scoped>
.grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
.item { padding: 18px; }
.icon { font-size: 22px; width: 36px; height: 36px; display: grid; place-items: center; border-radius: 10px; background: rgba(255,255,255,0.06); margin-bottom: 8px; }
.note { text-align: center; margin-top: 16px; }
@media (max-width: 900px) { .grid { grid-template-columns: 1fr 1fr; } }
@media (max-width: 520px) { .grid { grid-template-columns: 1fr; } }
</style>

