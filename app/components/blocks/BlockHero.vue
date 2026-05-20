<template>
  <section class="hero-wrapper">
    <div class="hero">
      <!-- glow behind blob -->
      <div class="hero-glow" aria-hidden="true"></div>

      <div class="hero-inner">
        <!-- main blob -->
        <img src="/blob1.png" class="blob" alt="" aria-hidden="true">
        <!-- small accent blob -->
        <img src="/blob2.png" class="blob-sm" alt="" aria-hidden="true">

        <div class="content">
          <div class="hero-left">
            <span class="hero-label">Видеореклама</span>
            <h1>OLV</h1>
          </div>

          <div class="hero-text">
            <p class="hero-description">
              Увеличиваем узнаваемость бренда<br>
              за счёт расширения охвата и точечного<br>
              таргетинга на вашу целевую аудиторию
            </p>
            <button class="hero-cta" @click="$emit('open')">
              Оставить заявку
              <span class="hero-cta-icon">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                  <path d="M7 17L17 7M17 7H7M17 7v10"/>
                </svg>
              </span>
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
defineEmits(['open'])
</script>

<style scoped>
/* ── Wrapper ── */
.hero-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 88px 20px 0;   /* 68px header + 20px gap */
  background: transparent;
}

/* ── Card ── */
.hero {
  background: #111118;
  border-radius: 28px;
  max-width: 1240px;
  width: 100%;
  position: relative;
  overflow: hidden;
  border: 1px solid rgba(255,255,255,.06);
  box-shadow: 0 32px 64px rgba(0,0,0,.55), inset 0 1px 0 rgba(255,255,255,.04);
}

/* purple radial glow */
.hero-glow {
  position: absolute;
  top: -80px; left: 35%;
  width: 600px; height: 600px;
  background: radial-gradient(circle, rgba(109,40,217,.22) 0%, transparent 70%);
  pointer-events: none;
  z-index: 0;
}

.hero-inner {
  position: relative;
  width: 100%;
  height: 580px;
}

/* ── Blobs ── */
.blob {
  position: absolute;
  left: 201px; top: 0;
  width: 900px;
  z-index: 1;
  pointer-events: none;
  user-select: none;
  animation: blobFloat 9s ease-in-out infinite;
}
.blob-sm {
  position: absolute;
  top: 24px; right: 32px;
  width: 140px;
  z-index: 2;
  pointer-events: none;
  animation: blobFloat2 6s ease-in-out infinite;
}
@keyframes blobFloat {
  0%,100% { transform: translateY(0); }
  50%      { transform: translateY(-16px); }
}
@keyframes blobFloat2 {
  0%,100% { transform: translateY(0) rotate(0deg); }
  50%      { transform: translateY(-10px) rotate(6deg); }
}

/* ── Content ── */
.content {
  position: relative;
  z-index: 10;
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  padding: 0 64px;
  height: 100%;
}

/* ── Left ── */
.hero-left {
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding-bottom: 44px;
}
.hero-label {
  font-family: 'Syne', sans-serif;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #a78bfa;
  margin-bottom: 6px;
}
h1 {
  font-family: "Playfair Display", serif;
  font-size: clamp(160px, 22vw, 420px);
  font-style: italic;
  font-weight: 900;
  color: #fff;
  line-height: .82;
  margin: 0;
  position: relative;
  left: -4px;
  text-shadow: 0 0 80px rgba(139,92,246,.12);
}

/* ── Right ── */
.hero-text {
  max-width: 330px;
  text-align: right;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding-bottom: 36px;
  gap: 28px;
}
.hero-description {
  text-align: right;
  margin: 0;
  font-size: 15px;
  line-height: 1.7;
  color: #c4c0d8;
  font-family: 'Syne', sans-serif;
}

/* ── CTA button ── */
.hero-cta {
  display: flex;
  align-items: center;
  gap: 10px;
  align-self: flex-end;
  background: #8B5CF6;
  color: #fff;
  border: none;
  border-radius: 50px;
  padding: 13px 28px;
  font-family: 'Syne', sans-serif;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition: all .3s;
  box-shadow: 0 8px 28px rgba(139,92,246,.4);
  animation: ctaPulse 3s ease-in-out infinite 2s;
}
.hero-cta:hover {
  background: #a78bfa;
  transform: translateY(-2px);
  box-shadow: 0 12px 36px rgba(139,92,246,.6);
}
.hero-cta-icon {
  width: 26px; height: 26px;
  background: rgba(255,255,255,.2);
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
}
.hero-cta-icon svg { width: 12px; height: 12px; }
@keyframes ctaPulse {
  0%,100% { box-shadow: 0 8px 28px rgba(139,92,246,.4), 0 0 0 0 rgba(139,92,246,.3); }
  50%      { box-shadow: 0 8px 28px rgba(139,92,246,.5), 0 0 0 8px rgba(139,92,246,0); }
}

/* ── Responsive ── */
@media (max-width: 1280px) {
  .content { padding: 0 40px; }
  h1 { font-size: 230px; }
  .hero-text { margin-right: 0; }
}
@media (max-width: 1024px) {
  h1 { font-size: 170px; }
  .hero-text { max-width: 260px; }
  .hero-description { font-size: 14px; }
}
@media (max-width: 768px) {
  .hero-wrapper { padding: 80px 14px 0; }
  .hero-inner { height: auto; min-height: 480px; }
  .content { flex-direction: column; justify-content: space-between; padding: 36px 28px; gap: 32px; align-items: flex-start; }
  .hero-left { justify-content: flex-start; padding-bottom: 0; }
  h1 { font-size: 110px; }
  .hero-text { max-width: 100%; text-align: left; }
  .hero-description { text-align: left; }
  .hero-cta { align-self: flex-start; }
  .blob { left: 50%; transform: translateX(-50%); width: 100%; max-width: 560px; opacity: .25; }
  .blob-sm { display: none; }
}
</style>
