<template>
  <section id="contact" class="contact-section">
    <div class="contact-inner">

      <!-- Left: form -->
      <div class="contact-left">
        <div class="contact-tag mc-reveal">
          <span class="contact-tag-dot"></span>Связаться с нами
        </div>
        <h2 class="contact-title mc-reveal">Контакты</h2>
        <p class="contact-sub mc-reveal">
          Оставьте заявку — и мы свяжемся с вами в ближайшее время
        </p>

        <div class="contact-form mc-reveal" style="transition-delay:.15s">
          <div class="cf-row">
            <UInput
              v-model="form.name"
              placeholder="Имя"
              size="lg"
              class="cf-input"
            />
            <UInput
              v-model="form.phone"
              placeholder="Телефон"
              size="lg"
              class="cf-input"
            />
          </div>
          <UInput
            v-model="form.email"
            placeholder="Email"
            size="lg"
            class="cf-input"
          />
          <UTextarea
            v-model="form.message"
            placeholder="Сообщение"
            :rows="4"
            class="cf-input"
          />

          <!-- Validation errors -->
          <div v-if="anyError" class="cf-errors">
            <p v-if="errors.name"    class="cf-error">{{ errors.name }}</p>
            <p v-if="errors.phone"   class="cf-error">{{ errors.phone }}</p>
            <p v-if="errors.email"   class="cf-error">{{ errors.email }}</p>
            <p v-if="errors.message" class="cf-error">{{ errors.message }}</p>
          </div>

          <button class="cf-submit" :disabled="loading" @click="submit">
            <span v-if="!loading">Отправить</span>
            <span v-else class="cf-loader"></span>
          </button>

          <p v-if="success" class="cf-success">✓ Заявка успешно отправлена!</p>
        </div>
      </div>

      <!-- Right: blob decoration -->
      <div class="contact-right mc-reveal" style="transition-delay:.2s" aria-hidden="true">
        <img src="/blob2.png" alt="" class="contact-blob">
        <div class="contact-blob-glow"></div>
      </div>

    </div>
  </section>
</template>

<script setup>
import { requestSchema } from '#shared/schemas/request'

const loading = ref(false)
const success = ref(false)

const form = reactive({ name: '', phone: '', email: '', message: '' })
const errors = reactive({ name: '', phone: '', email: '', message: '' })
const anyError = computed(() => Object.values(errors).some(Boolean))

const reset = () => { Object.keys(errors).forEach(k => errors[k] = '') }

const submit = async () => {
  reset()
  const result = requestSchema.safeParse(form)
  if (!result.success) {
    for (const issue of result.error.issues) {
      const f = issue.path[0]
      if (f in errors) errors[f] = issue.message
    }
    return
  }
  try {
    loading.value = true
    await $fetch('/api/requests', { method: 'POST', body: result.data })
    success.value = true
    Object.keys(form).forEach(k => form[k] = '')
    setTimeout(() => success.value = false, 4000)
  } catch (e) {
    errors.name = e?.statusMessage || 'Ошибка при отправке'
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.contact-section {
  background: #06060a;
  padding: 100px 40px 80px;
  border-top: 1px solid rgba(255,255,255,.06);
}
.contact-inner {
  max-width: 1180px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 420px;
  gap: 80px;
  align-items: center;
}

/* Tag */
.contact-tag {
  display: inline-flex; align-items: center; gap: 8px;
  background: rgba(139,92,246,.08);
  border: 1px solid rgba(139,92,246,.18);
  border-radius: 50px;
  padding: 5px 14px;
  font-family: 'Syne', sans-serif;
  font-size: 11px; font-weight: 700;
  letter-spacing: .12em; text-transform: uppercase;
  color: #a78bfa; margin-bottom: 18px;
}
.contact-tag-dot { width: 6px; height: 6px; border-radius: 50%; background: #a78bfa; }

/* Title */
.contact-title {
  font-family: 'Syne', sans-serif;
  font-size: clamp(28px, 4vw, 48px);
  font-weight: 700;
  color: #e8e7f2;
  line-height: 1.1;
  margin-bottom: 12px;
}
.contact-sub {
  font-family: 'Syne', sans-serif;
  font-size: 14px; color: #7b7a92;
  line-height: 1.6; margin-bottom: 40px;
}

/* Form */
.contact-form { display: flex; flex-direction: column; gap: 20px; }
.cf-row { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }

/* Override Nuxt UI input to dark */
.cf-input :deep(input),
.cf-input :deep(textarea) {
  background: rgba(255,255,255,.03) !important;
  color: #e8e7f2 !important;
  border: none !important;
  border-bottom: 1px solid rgba(255,255,255,.12) !important;
  border-radius: 0 !important;
  font-family: 'Syne', sans-serif !important;
  font-size: 14px !important;
  padding-left: 0 !important;
  padding-right: 0 !important;
  transition: border-color .25s !important;
  box-shadow: none !important;
}
.cf-input :deep(input::placeholder),
.cf-input :deep(textarea::placeholder) { color: #4a4960 !important; }
.cf-input :deep(input:focus),
.cf-input :deep(textarea:focus) {
  border-bottom-color: #a78bfa !important;
  box-shadow: none !important;
  outline: none !important;
}

/* Errors */
.cf-errors { display: flex; flex-direction: column; gap: 4px; }
.cf-error { font-size: 12px; color: #f87171; font-family: 'Syne', sans-serif; }

/* Submit */
.cf-submit {
  align-self: flex-start;
  display: flex; align-items: center; gap: 10px;
  background: #8B5CF6;
  color: #fff; border: none;
  border-radius: 50px;
  padding: 14px 32px;
  font-family: 'Syne', sans-serif;
  font-size: 15px; font-weight: 700;
  cursor: pointer;
  transition: all .3s;
  box-shadow: 0 8px 28px rgba(139,92,246,.4);
}
.cf-submit:hover:not(:disabled) {
  background: #a78bfa;
  transform: translateY(-2px);
  box-shadow: 0 12px 36px rgba(139,92,246,.6);
}
.cf-submit:disabled { opacity: .6; cursor: not-allowed; }

.cf-loader {
  display: block;
  width: 18px; height: 18px;
  border: 2px solid rgba(255,255,255,.3);
  border-top-color: #fff;
  border-radius: 50%;
  animation: spin .7s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

.cf-success {
  font-family: 'Syne', sans-serif;
  font-size: 14px; font-weight: 700;
  color: #4ade80;
  animation: fadeIn .4s ease;
}
@keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: none; } }

/* Blob decoration */
.contact-right {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}
.contact-blob {
  width: 100%; max-width: 380px;
  filter: drop-shadow(0 0 40px rgba(109,40,217,.35));
  animation: blobFloat 8s ease-in-out infinite;
}
.contact-blob-glow {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at center, rgba(109,40,217,.15) 0%, transparent 70%);
  pointer-events: none;
}
@keyframes blobFloat {
  0%,100% { transform: translateY(0); }
  50%      { transform: translateY(-14px); }
}

@media (max-width: 900px) {
  .contact-inner { grid-template-columns: 1fr; gap: 48px; }
  .contact-right { display: none; }
}
@media (max-width: 600px) {
  .contact-section { padding: 72px 20px 60px; }
  .cf-row { grid-template-columns: 1fr; }
}
</style>
