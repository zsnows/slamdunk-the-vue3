<script setup>
import { ref } from 'vue'

const messages = ref([
  { id: 1, role: 'assistant', content: '你好！我可以帮助你头脑风暴营销文案。' },
  { id: 2, role: 'user', content: '为我们的新品写一段 50 字海报文案。' },
])
const input = ref('')

function send() {
  if (!input.value.trim()) return
  messages.value.push({ id: Date.now(), role: 'user', content: input.value })
  input.value = ''
  setTimeout(() => messages.value.push({ id: Date.now()+1, role: 'assistant', content: '好的，已生成三条不同风格的文案供你选择。' }), 600)
}
</script>

<template>
  <div id="demo" class="chat card">
    <div class="head">
      <h2>即时体验</h2>
      <p class="muted">一个轻量的聊天预览，展示消息渲染与输入交互。</p>
    </div>
    <div class="thread">
      <div v-for="m in messages" :key="m.id" class="row" :class="m.role">
        <div class="avatar">{{ m.role === 'assistant' ? '🤖' : '🧑' }}</div>
        <div class="bubble">{{ m.content }}</div>
      </div>
    </div>
    <div class="composer">
      <input v-model="input" placeholder="输入消息…" @keydown.enter="send" />
      <button class="primary" @click="send">发送</button>
    </div>
  </div>
  
</template>

<style scoped>
.chat { padding: 16px; }
.head { margin-bottom: 10px; }
.thread { display: grid; gap: 10px; max-height: 340px; overflow: auto; padding: 8px; background: rgba(255,255,255,0.03); border-radius: 12px; border: 1px solid rgba(255,255,255,0.06); }
.row { display: grid; grid-template-columns: 36px 1fr; gap: 10px; align-items: start; }
.row.user .bubble { background: linear-gradient(180deg, rgba(110,168,254,0.2), rgba(110,168,254,0.08)); }
.avatar { width: 36px; height: 36px; display: grid; place-items: center; border-radius: 10px; background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.08); }
.bubble { padding: 10px 12px; border-radius: 12px; border: 1px solid rgba(255,255,255,0.08); background: rgba(255,255,255,0.04); }
.composer { display: grid; grid-template-columns: 1fr auto; gap: 10px; margin-top: 12px; }
input { height: 40px; border-radius: 10px; padding: 0 12px; border: 1px solid rgba(255,255,255,0.12); background: rgba(255,255,255,0.03); color: var(--text); }
input::placeholder { color: var(--muted); }
</style>

