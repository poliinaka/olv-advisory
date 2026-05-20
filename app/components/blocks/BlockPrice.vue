<template>
  <section id="price" class="price-section">
    <div class="price-inner">

      <div class="price-label mc-reveal">Тарифы</div>
      <h2 class="price-title mc-reveal">ТАРИФЫ</h2>

      <!-- Loaded tariffs -->
      <div v-if="tariffs.length" class="price-grid">
        <div
          v-for="(tariff, i) in tariffs"
          :key="tariff.id"
          class="price-card mc-reveal"
          :class="{ 'price-card--premium': i % 2 !== 0 }"
          :style="`transition-delay:${i * .12}s`"
        >
          <div class="price-badge" :class="{ 'price-badge--premium': i % 2 !== 0 }">
            {{ String(i + 1).padStart(2, '0') }}
          </div>
          <h3 class="price-name">{{ tariff.title }}</h3>
          <p class="price-desc">{{ tariff.description }}</p>
          <div class="price-amount">
            <span class="price-num">{{ Number(tariff.price).toLocaleString('ru') }}</span>
            <span class="price-rub"> ₽</span>
            <div class="price-per">в месяц</div>
          </div>
          <button
            class="price-cta"
            :class="{ 'price-cta--premium': i % 2 !== 0 }"
            @click="$emit('open')"
          >
            Оставить заявку
            <span class="price-cta-arrow">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                <path d="M7 17L17 7M17 7H7M17 7v10"/>
              </svg>
            </span>
          </button>
        </div>
      </div>

      <!-- Empty state -->
      <div v-else class="price-empty mc-reveal">
        <div class="price-empty-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
            <path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/>
          </svg>
        </div>
        <p class="price-empty-text">Тарифы пока не добавлены</p>
        <p class="price-empty-sub">Добавьте тарифы в панели администратора</p>
      </div>

    </div>
  </section>
</template>

<script setup lang="ts">
defineEmits(['open'])

const { data: tariffsData } = await useFetch<any[]>('/api/tariffs')
const tariffs = computed(() => tariffsData.value ?? [])
</script>

<style scoped>
.price-section {
  background: #0e0e14;
  padding: 100px 40px;
}
.price-inner {
  max-width: 1180px;
  margin: 0 auto;
}

.price-label {
  font-family: 'Syne', sans-serif;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: .28em;
  text-transform: uppercase;
  color: #a78bfa;
  margin-bottom: 14px;
}
.price-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(48px, 7vw, 80px);
  font-weight: 900;
  color: #e8e7f2;
  letter-spacing: -.02em;
  line-height: 1;
  margin-bottom: 56px;
  font-style: italic;
}

/* Grid */
.price-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 22px;
}

/* Card */
.price-card {
  background: #13131a;
  border-radius: 24px;
  padding: 44px 40px 40px;
  border: 1px solid rgba(255,255,255,.06);
  position: relative;
  overflow: hidden;
  transition: transform .35s, border-color .35s, box-shadow .35s;
}
.price-card::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 2px;
  background: linear-gradient(90deg, transparent, #8B5CF6, transparent);
  opacity: 0;
  transition: opacity .3s;
}
.price-card:hover {
  border-color: rgba(139,92,246,.28);
  transform: translateY(-5px);
  box-shadow: 0 24px 56px rgba(0,0,0,.4), 0 0 28px rgba(139,92,246,.08);
}
.price-card:hover::before { opacity: 1; }

.price-card--premium {
  background: linear-gradient(135deg, rgba(109,40,217,.12) 0%, #13131a 55%);
  border-color: rgba(139,92,246,.22);
}
.price-card--premium::before { opacity: .5; }

/* Badge */
.price-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 36px; height: 36px;
  background: rgba(139,92,246,.14);
  color: #a78bfa;
  border-radius: 10px;
  font-family: 'Syne', sans-serif;
  font-size: 12px;
  font-weight: 800;
  margin-bottom: 26px;
}
.price-badge--premium {
  background: #8B5CF6;
  color: #fff;
}

/* Name */
.price-name {
  font-family: 'Syne', sans-serif;
  font-size: 26px;
  font-weight: 700;
  color: #e8e7f2;
  line-height: 1;
  margin-bottom: 14px;
}

/* Description */
.price-desc {
  font-family: 'Syne', sans-serif;
  font-size: 13.5px;
  line-height: 1.7;
  color: #7b7a92;
  margin-bottom: 32px;
}

/* Price */
.price-amount { margin-bottom: 28px; }
.price-num {
  font-family: 'Syne', sans-serif;
  font-size: 34px;
  font-weight: 800;
  color: #a78bfa;
}
.price-rub {
  font-family: 'Syne', sans-serif;
  font-size: 24px;
  font-weight: 700;
  color: #e8e7f2;
}
.price-per {
  font-family: 'Syne', sans-serif;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: .08em;
  text-transform: uppercase;
  color: #4a4960;
  margin-top: 2px;
}

/* CTA */
.price-cta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  background: rgba(139,92,246,.1);
  border: 1px solid rgba(139,92,246,.25);
  color: #a78bfa;
  border-radius: 50px;
  padding: 13px 22px;
  font-family: 'Syne', sans-serif;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition: all .25s;
}
.price-cta:hover {
  background: #8B5CF6;
  border-color: #8B5CF6;
  color: #fff;
  transform: translateY(-1px);
  box-shadow: 0 8px 24px rgba(139,92,246,.4);
}
.price-cta--premium {
  background: #8B5CF6;
  border-color: #8B5CF6;
  color: #fff;
  box-shadow: 0 6px 22px rgba(139,92,246,.3);
}
.price-cta--premium:hover {
  background: #a78bfa;
  box-shadow: 0 10px 30px rgba(139,92,246,.5);
}
.price-cta-arrow {
  width: 28px; height: 28px;
  background: rgba(255,255,255,.15);
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
}
.price-cta-arrow svg { width: 12px; height: 12px; }

/* Empty */
.price-empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  padding: 80px 20px;
  text-align: center;
}
.price-empty-icon {
  width: 52px; height: 52px;
  border-radius: 14px;
  background: rgba(139,92,246,.1);
  display: flex; align-items: center; justify-content: center;
  color: #a78bfa;
}
.price-empty-icon svg { width: 24px; height: 24px; }
.price-empty-text { font-size: 16px; font-weight: 700; color: #e8e7f2; }
.price-empty-sub  { font-size: 14px; color: #7b7a92; }

@media (max-width: 600px) {
  .price-section { padding: 72px 20px; }
}
</style>
