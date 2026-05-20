<template>
  <header class="mc-header">
    <div class="mc-header-inner">
      <NuxtLink to="/" class="mc-logo">
        медиа<span>контекст</span>
      </NuxtLink>

      <nav class="mc-nav">
        <a href="#features" class="mc-nav-link">Услуги</a>
        <a href="#price"    class="mc-nav-link">Цены</a>
        <a href="#contact"  class="mc-nav-link">Контакты</a>
      </nav>

      <div class="mc-header-actions">
        <div class="mc-cta-wrap">
          <div class="mc-badge" :class="{ 'mc-badge--pulse': requestsCount > 0 }">
            {{ requestsCount }}
          </div>
          <button class="mc-btn-primary" @click="$emit('open')">
            Оставить заявку
            <span class="mc-btn-arrow">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 17L17 7M17 7H7M17 7v10"/></svg>
            </span>
          </button>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
defineEmits(['open'])

const requestsCount = ref(0)

onMounted(() => {
  const loadCount = async () => {
    const result = await $fetch<{ count: number }>('/api/requests/count')
    requestsCount.value = result.count
  }
  loadCount()

  const protocol = location.protocol === 'https:' ? 'wss' : 'ws'
  const ws = new WebSocket(`${protocol}://${location.host}/ws`)
  ws.onmessage = (event) => {
    const data = JSON.parse(event.data)
    if (data.type === 'requests-count') requestsCount.value = data.count
  }
})
</script>

<style scoped>
.mc-header {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 100;
  height: 68px;
  background: rgba(6,6,10,.78);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(255,255,255,.07);
  transition: background .3s;
}
.mc-header-inner {
  max-width: 1280px;
  margin: 0 auto;
  height: 100%;
  padding: 0 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}
.mc-logo {
  font-family: 'Syne', sans-serif;
  font-weight: 800;
  font-size: 15px;
  letter-spacing: .07em;
  text-transform: lowercase;
  color: #e8e7f2;
  text-decoration: none;
  white-space: nowrap;
}
.mc-logo span { color: #a78bfa; }
.mc-nav { display: flex; gap: 32px; }
.mc-nav-link {
  font-size: 14px; font-weight: 600;
  color: #7b7a92; text-decoration: none;
  transition: color .2s;
}
.mc-nav-link:hover { color: #e8e7f2; }
.mc-header-actions { display: flex; align-items: center; gap: 10px; }
.mc-cta-wrap { position: relative; }

.mc-badge {
  position: absolute;
  top: -10px; right: 28px;
  min-width: 22px; height: 22px;
  background: #8B5CF6;
  color: #fff;
  border-radius: 20px;
  font-size: 11px; font-weight: 800;
  display: flex; align-items: center; justify-content: center;
  padding: 0 5px;
  border: 2px solid #06060a;
  z-index: 2;
}
.mc-badge--pulse { animation: badgePulse 2.5s ease-in-out infinite; }
@keyframes badgePulse {
  0%,100% { box-shadow: 0 0 0 0 rgba(139,92,246,.5); }
  50%      { box-shadow: 0 0 0 5px rgba(139,92,246,0); }
}

.mc-btn-primary {
  display: flex; align-items: center; gap: 10px;
  background: #8B5CF6; color: #fff;
  border: none; border-radius: 50px;
  padding: 10px 20px;
  font-family: 'Syne', sans-serif;
  font-size: 13px; font-weight: 700;
  cursor: pointer;
  transition: all .25s;
  box-shadow: 0 0 20px rgba(139,92,246,.3);
  white-space: nowrap;
}
.mc-btn-primary:hover {
  background: #a78bfa;
  box-shadow: 0 0 28px rgba(139,92,246,.5);
  transform: translateY(-1px);
}
.mc-btn-arrow {
  width: 22px; height: 22px;
  background: rgba(255,255,255,.2);
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
}
.mc-btn-arrow svg { width: 11px; height: 11px; }


@media (max-width: 768px) {
  .mc-nav { display: none; }
  .mc-header-inner { padding: 0 20px; }
}
</style>
