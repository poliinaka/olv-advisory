<template>
  <section id="features" class="feat-section">
    <div class="feat-inner">

      <div class="feat-tag mc-reveal">
        <span class="feat-tag-dot"></span>Особенности
      </div>
      <h2 class="feat-title mc-reveal">
        Особенности <em>OLV</em> рекламы
      </h2>

      <div class="feat-grid">
        <div
          v-for="(item, i) in features"
          :key="i"
          class="feat-card mc-reveal"
          :style="`transition-delay:${i * .1}s`"
        >
          <div class="feat-num">{{ String(i + 1).padStart(2, '0') }}</div>
          <h3 class="feat-card-title">{{ item.title }}</h3>
          <p  class="feat-card-text">{{ item.text }}</p>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
const features = [
  {
    title: 'Brandformance инструмент',
    text:  'Относится к связке Brand + Performance: одновременно растит узнаваемость и приносит измеримый результат.'
  },
  {
    title: 'Точный прогноз результатов',
    text:  'Развитая аналитика позволяет предсказывать охват, досмотры и конверсии ещё до запуска кампании.'
  },
  {
    title: 'Широкие возможности аналитики',
    text:  'Детальные отчёты по показателям: VTR, CPV, BR, Brand Lift — полный контроль над эффективностью.'
  },
]

import { onMounted } from 'vue'
onMounted(() => {
  const els = document.querySelectorAll('.mc-reveal')
  const obs = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible') })
  }, { threshold: .12 })
  els.forEach(el => obs.observe(el))
})
</script>

<style scoped>
.feat-section {
  background: #f5f4fb;
  padding: 100px 40px;
}
.feat-inner {
  max-width: 1180px;
  margin: 0 auto;
}

/* Tag */
.feat-tag {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: rgba(139,92,246,.1);
  border: 1px solid rgba(139,92,246,.2);
  border-radius: 50px;
  padding: 5px 14px;
  font-family: 'Syne', sans-serif;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: .12em;
  text-transform: uppercase;
  color: #7c3aed;
  margin-bottom: 20px;
}
.feat-tag-dot {
  width: 6px; height: 6px;
  border-radius: 50%;
  background: #7c3aed;
}

/* Title */
.feat-title {
  font-family: 'Syne', sans-serif;
  font-size: clamp(28px, 4vw, 46px);
  font-weight: 700;
  color: #0e0e14;
  line-height: 1.15;
  margin-bottom: 56px;
}
.feat-title em {
  font-style: italic;
  color: #7c3aed;
}

/* Grid */
.feat-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

/* Card */
.feat-card {
  background: #fff;
  border-radius: 20px;
  padding: 32px 28px;
  border: 1px solid rgba(0,0,0,.07);
  box-shadow: 0 4px 20px rgba(0,0,0,.05);
  position: relative;
  overflow: hidden;
  transition: transform .3s, box-shadow .3s, border-color .3s;
}
.feat-card::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(139,92,246,.05) 0%, transparent 60%);
  opacity: 0;
  transition: opacity .3s;
}
.feat-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 40px rgba(0,0,0,.1);
  border-color: rgba(139,92,246,.18);
}
.feat-card:hover::before { opacity: 1; }

.feat-num {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 40px; height: 40px;
  background: #0e0e14;
  color: #a78bfa;
  border-radius: 10px;
  font-family: 'Syne', sans-serif;
  font-size: 13px;
  font-weight: 800;
  margin-bottom: 20px;
}
.feat-card-title {
  font-family: 'Syne', sans-serif;
  font-size: 16px;
  font-weight: 700;
  color: #0e0e14;
  line-height: 1.4;
  margin-bottom: 10px;
}
.feat-card-text {
  font-size: 14px;
  line-height: 1.65;
  color: #5a5870;
}

@media (max-width: 900px) {
  .feat-grid { grid-template-columns: 1fr 1fr; }
}
@media (max-width: 600px) {
  .feat-section { padding: 72px 20px; }
  .feat-grid { grid-template-columns: 1fr; }
}
</style>
