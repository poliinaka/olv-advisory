<template>
  <section class="ben-section">
    <div class="ben-inner">

      <div class="ben-header">
        <div class="ben-tag mc-reveal">
          <span class="ben-tag-dot"></span>Преимущества
        </div>
        <h2 class="ben-title mc-reveal">
          Главные <em>преимущества</em><br>OLV рекламы
        </h2>
      </div>

      <!-- Row 1 -->
      <div class="ben-row">
        <div class="ben-card mc-reveal" style="transition-delay:.05s">
          <div class="ben-num">01</div>
          <h3 class="ben-card-title">Повышение узнаваемости бренда</h3>
          <p class="ben-card-text">
            Реклама позволяет достичь значительной аудитории благодаря размещению на популярных платформах и социальных сетях.
          </p>
        </div>
        <div class="ben-blob-card mc-reveal" style="transition-delay:.15s">
          <img src="/blob3.png" alt="" class="ben-blob-img" aria-hidden="true">
          <div class="ben-blob-glow"></div>
        </div>
        <div class="ben-card mc-reveal" style="transition-delay:.25s">
          <div class="ben-num">02</div>
          <h3 class="ben-card-title">Целевая сегментация</h3>
          <p class="ben-card-text">
            С помощью OLV можно точно нацелить сообщения на конкретные группы пользователей по интересам, поведению и демографии.
          </p>
        </div>
      </div>

      <!-- Row 2 -->
      <div class="ben-row">
        <div class="ben-card mc-reveal" style="transition-delay:.1s">
          <div class="ben-num">03</div>
          <h3 class="ben-card-title">Интерактивность и вовлечённость</h3>
          <p class="ben-card-text">
            OLV предоставляет интерактивные форматы, стимулирующие нажатие на кнопку, участие в опросах или конкурсах.
          </p>
        </div>
        <div class="ben-card mc-reveal" style="transition-delay:.2s">
          <div class="ben-num">04</div>
          <h3 class="ben-card-title">Измеримость результатов</h3>
          <p class="ben-card-text">
            Обширные аналитические инструменты для отслеживания VTR, CPV, Brand Lift и оптимизации рентабельности инвестиций.
          </p>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.ben-section {
  background: #06060a;
  padding: 100px 40px;
}
.ben-inner {
  max-width: 1180px;
  margin: 0 auto;
}

/* Header */
.ben-header { margin-bottom: 48px; }
.ben-tag {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: rgba(139,92,246,.08);
  border: 1px solid rgba(139,92,246,.18);
  border-radius: 50px;
  padding: 5px 14px;
  font-family: 'Syne', sans-serif;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: .12em;
  text-transform: uppercase;
  color: #a78bfa;
  margin-bottom: 18px;
}
.ben-tag-dot { width: 6px; height: 6px; border-radius: 50%; background: #a78bfa; }
.ben-title {
  font-family: 'Syne', sans-serif;
  font-size: clamp(28px, 4vw, 48px);
  font-weight: 700;
  color: #e8e7f2;
  line-height: 1.15;
  margin: 0;
}
.ben-title em { font-style: italic; color: #a78bfa; }

/* Rows */
.ben-row {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 18px;
  margin-bottom: 18px;
}
.ben-row:last-child { grid-template-columns: 1fr 1fr; margin-bottom: 0; }

/* Card */
.ben-card {
  background: #13131a;
  border-radius: 20px;
  padding: 32px 28px;
  border: 1px solid rgba(255,255,255,.06);
  position: relative;
  overflow: hidden;
  transition: transform .3s, border-color .3s, box-shadow .3s;
}
.ben-card::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(139,92,246,.07) 0%, transparent 60%);
  opacity: 0;
  transition: opacity .3s;
}
.ben-card:hover {
  border-color: rgba(139,92,246,.3);
  transform: translateY(-3px);
  box-shadow: 0 16px 48px rgba(0,0,0,.3);
}
.ben-card:hover::after { opacity: 1; }

.ben-num {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 38px; height: 38px;
  background: rgba(139,92,246,.14);
  color: #a78bfa;
  border-radius: 10px;
  font-family: 'Syne', sans-serif;
  font-size: 12px;
  font-weight: 800;
  margin-bottom: 18px;
}
.ben-card-title {
  font-family: 'Syne', sans-serif;
  font-size: 16px;
  font-weight: 700;
  color: #e8e7f2;
  line-height: 1.35;
  margin-bottom: 10px;
}
.ben-card-text {
  font-size: 13.5px;
  line-height: 1.7;
  color: #7b7a92;
  font-family: 'Syne', sans-serif;
}

/* Blob card */
.ben-blob-card {
  background: #13131a;
  border-radius: 20px;
  border: 1px solid rgba(255,255,255,.06);
  overflow: hidden;
  position: relative;
  min-height: 180px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.ben-blob-img {
  width: 85%;
  object-fit: contain;
  position: relative;
  z-index: 1;
  animation: blobFloat 8s ease-in-out infinite;
}
.ben-blob-glow {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at center, rgba(109,40,217,.2) 0%, transparent 70%);
}
@keyframes blobFloat {
  0%,100% { transform: translateY(0); }
  50%      { transform: translateY(-12px); }
}

@media (max-width: 960px) {
  .ben-row              { grid-template-columns: 1fr 1fr; }
  .ben-row:last-child   { grid-template-columns: 1fr 1fr; }
  .ben-blob-card        { display: none; }
}
@media (max-width: 600px) {
  .ben-section          { padding: 72px 20px; }
  .ben-row              { grid-template-columns: 1fr; }
  .ben-row:last-child   { grid-template-columns: 1fr; }
}
</style>
