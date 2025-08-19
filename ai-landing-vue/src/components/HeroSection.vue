<script setup>
</script>

<template>
  <section class="hero">
    <div class="container hero-inner">
      <div class="head">
        <span class="pill"><span style="width:8px;height:8px;border-radius:999px;background:var(--success);"></span> 新一代 AI 助手平台</span>
        <h1>构建、连接、部署你的智能工作流</h1>
        <p class="muted">用自然语言驱动自动化，连接数据库、API、文件与团队，几分钟即可搭建你的智能应用。</p>
        <div class="cta">
          <button class="primary">免费开始</button>
          <button class="ghost">观看演示</button>
        </div>
        <div class="stats">
          <div><strong>10k+</strong><span class="muted">开发者</span></div>
          <div><strong>200+</strong><span class="muted">集成</span></div>
          <div><strong>99.9%</strong><span class="muted">SLA</span></div>
        </div>
      </div>
      <div class="preview card">
        <div class="chat-row">
          <div class="avatar">🤖</div>
          <div class="bubble">我可以帮你总结 PDF，并同步到你的知识库。</div>
        </div>
        <div class="chat-row self">
          <div class="avatar">🧑</div>
          <div class="bubble">把这份季度报告提取关键指标并生成图表。</div>
        </div>
        <div class="chat-row">
          <div class="avatar">🤖</div>
          <div class="bubble">好的，已连接数据源，生成中……</div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero { padding: 80px 0 16px; }
.hero-inner { display: grid; grid-template-columns: 1.2fr 1fr; gap: 32px; align-items: center; }
.head h1 { margin-top: 14px; }
.head p { margin: 12px 0 20px; }
.cta { display: flex; gap: 12px; }
.stats { display: grid; grid-auto-flow: column; gap: 24px; margin-top: 20px; }
.stats strong { font-size: 1.25rem; }
.preview { padding: 16px; }
.chat-row { display: grid; grid-template-columns: 36px 1fr; gap: 10px; align-items: start; margin-bottom: 12px; }
.chat-row.self .bubble { background: linear-gradient(180deg, rgba(110,168,254,0.2), rgba(110,168,254,0.08)); }
.avatar { width: 36px; height: 36px; display: grid; place-items: center; border-radius: 10px; background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.08); }
.bubble { padding: 12px 14px; border-radius: 12px; border: 1px solid rgba(255,255,255,0.08); background: rgba(255,255,255,0.04); }
@media (max-width: 900px) {
  .hero-inner { grid-template-columns: 1fr; }
}
</style>

