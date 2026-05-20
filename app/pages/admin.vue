<template>
  <div class="adm-layout">

    <!-- ─── Sidebar ─── -->
    <aside class="adm-sidebar">
      <div class="adm-sidebar-logo">
        <span class="adm-logo-text">медиа<span>контекст</span></span>
        <span class="adm-logo-sub">Панель управления</span>
      </div>

      <nav class="adm-nav">
        <span class="adm-nav-section">Контент</span>

        <button
          class="adm-nav-item"
          :class="{ 'adm-nav-item--active': tab === 'tariffs' }"
          @click="tab = 'tariffs'"
        >
          <svg class="adm-nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/>
          </svg>
          Тарифы
        </button>

        <button
          class="adm-nav-item"
          :class="{ 'adm-nav-item--active': tab === 'requests' }"
          @click="tab = 'requests'"
        >
          <svg class="adm-nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/>
          </svg>
          Заявки
          <span v-if="requests.length" class="adm-nav-badge">{{ requests.length }}</span>
        </button>
      </nav>

      <div class="adm-sidebar-footer">
        <NuxtLink to="/" class="adm-back-btn">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M19 12H5M12 5l-7 7 7 7"/>
          </svg>
          На главную
        </NuxtLink>
      </div>
    </aside>

    <!-- ─── Main ─── -->
    <div class="adm-main">

      <!-- Topbar -->
      <header class="adm-topbar">
        <div class="adm-topbar-title">
          {{ tab === 'tariffs' ? 'Тарифы' : 'Заявки' }}
        </div>
        <div class="adm-topbar-actions">
          <button
            v-if="tab === 'tariffs'"
            class="adm-btn-primary"
            @click="openAddModal"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" width="14" height="14">
              <line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/>
            </svg>
            Добавить тариф
          </button>
        </div>
      </header>

      <!-- Content -->
      <div class="adm-content">

        <!-- ── TARIFFS TAB ── -->
        <div v-if="tab === 'tariffs'">

          <!-- Add / Edit form card -->
          <div class="adm-form-card" v-if="showForm">
            <div class="adm-form-header">
              <h3 class="adm-form-title">{{ editingId ? 'Редактировать тариф' : 'Новый тариф' }}</h3>
              <button class="adm-close-btn" @click="closeForm">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                  <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
                </svg>
              </button>
            </div>
            <div class="adm-form-grid">
              <div class="adm-field">
                <label class="adm-label">Название тарифа</label>
                <UInput v-model="tariffForm.title" placeholder="Например: Премиум" size="lg" class="adm-input" />
              </div>
              <div class="adm-field">
                <label class="adm-label">Цена (₽/мес)</label>
                <UInput v-model="tariffForm.price" placeholder="50000" type="number" size="lg" class="adm-input" />
              </div>
            </div>
            <div class="adm-field">
              <label class="adm-label">Описание</label>
              <UTextarea v-model="tariffForm.description" placeholder="Что входит в тариф..." :rows="3" class="adm-input" />
            </div>
            <div class="adm-form-footer">
              <button class="adm-btn-ghost" @click="closeForm">Отмена</button>
              <button class="adm-btn-primary" :disabled="tariffLoading" @click="createTariff">
                <span class="adm-loader" v-if="tariffLoading"></span>
                <span v-else>{{ editingId ? 'Сохранить' : 'Добавить тариф' }}</span>
              </button>
            </div>
          </div>

          <!-- Tariff cards grid -->
          <div v-if="tariffs.length" class="adm-tariff-grid">
            <div
              v-for="(tariff, i) in tariffs"
              :key="tariff.id"
              class="adm-tariff-card"
              :class="{ 'adm-tariff-card--premium': i % 2 !== 0 }"
            >
              <div class="adm-tariff-badge" :class="{ 'adm-tariff-badge--premium': i % 2 !== 0 }">
                {{ String(i + 1).padStart(2, '0') }}
              </div>
              <h3 class="adm-tariff-name">{{ tariff.title }}</h3>
              <p class="adm-tariff-desc">{{ tariff.description }}</p>
              <div class="adm-tariff-price">
                {{ Number(tariff.price).toLocaleString('ru') }} <span>₽ / мес</span>
              </div>
              <div class="adm-tariff-actions">
                <button class="adm-action-btn" @click="editTariff(tariff)" title="Редактировать">
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M11 4H4a2 2 0 00-2 2v14a2 2 0 002 2h14a2 2 0 002-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 013 3L12 15l-4 1 1-4 9.5-9.5z"/></svg>
                </button>
                <button class="adm-action-btn adm-action-btn--danger" @click="deleteTariff(tariff.id)" title="Удалить">
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14H6L5 6M10 11v6M14 11v6M9 6V4h6v2"/></svg>
                </button>
              </div>
            </div>

            <!-- Add new placeholder -->
            <div class="adm-tariff-add" @click="openAddModal">
              <div class="adm-add-icon">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                  <line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/>
                </svg>
              </div>
              <span>Добавить тариф</span>
            </div>
          </div>

          <!-- Empty tariffs -->
          <div v-else-if="!showForm" class="adm-empty">
            <div class="adm-empty-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/></svg>
            </div>
            <p class="adm-empty-title">Тарифы не добавлены</p>
            <p class="adm-empty-sub">Добавьте первый тариф, чтобы он появился на сайте</p>
            <button class="adm-btn-primary" @click="openAddModal">Добавить первый тариф</button>
          </div>
        </div>

        <!-- ── REQUESTS TAB ── -->
        <div v-if="tab === 'requests'">
          <div v-if="loading" class="adm-empty">
            <div class="adm-loader adm-loader--lg"></div>
            <p class="adm-empty-sub">Загрузка заявок...</p>
          </div>

          <div v-else-if="!requests.length" class="adm-empty">
            <div class="adm-empty-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg>
            </div>
            <p class="adm-empty-title">Заявок пока нет</p>
            <p class="adm-empty-sub">Здесь будут появляться заявки с сайта</p>
          </div>

          <div v-else class="adm-table-wrap">
            <table class="adm-table">
              <thead>
                <tr>
                  <th>Клиент</th>
                  <th>Телефон</th>
                  <th>Email</th>
                  <th>Сообщение</th>
                  <th>Дата</th>
                  <th></th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="item in requests"
                  :key="item.id"
                  class="adm-table-row"
                >
                  <td>
                    <div class="adm-td-name">
                      <div class="adm-avatar">{{ item.name.slice(0,2).toUpperCase() }}</div>
                      <span>{{ item.name }}</span>
                    </div>
                  </td>
                  <td class="adm-td-muted">{{ item.phone }}</td>
                  <td class="adm-td-muted">{{ item.email }}</td>
                  <td class="adm-td-msg">{{ item.message }}</td>
                  <td class="adm-td-date">
                    {{ new Date(item.createdAt).toLocaleDateString('ru', { day:'2-digit', month:'2-digit', year:'numeric' }) }}
                  </td>
                  <td>
                    <button class="adm-action-btn adm-action-btn--danger" @click="deleteRequest(item.id)" title="Удалить">
                      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14H6L5 6M10 11v6M14 11v6M9 6V4h6v2"/></svg>
                    </button>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

      </div>
    </div>

    <!-- ── Toast ── -->
    <div class="adm-toast" :class="{ 'adm-toast--show': toast.show }">
      <span class="adm-toast-dot" :class="`adm-toast-dot--${toast.type}`"></span>
      {{ toast.text }}
    </div>

  </div>
</template>

<script setup lang="ts">
import { tariffSchema } from '#shared/schemas/tariff'

const tab = ref<'tariffs' | 'requests'>('tariffs')
const requests = ref<any[]>([])
const tariffs  = ref<any[]>([])
const loading  = ref(true)
const tariffLoading = ref(false)
const showForm  = ref(false)
const editingId = ref<number | null>(null)

const tariffForm = reactive({ title: '', price: '', description: '' })
const toast = reactive({ show: false, text: '', type: 'success' })

let toastTimer: ReturnType<typeof setTimeout>
const showToast = (text: string, type = 'success') => {
  toast.text = text; toast.type = type; toast.show = true
  clearTimeout(toastTimer)
  toastTimer = setTimeout(() => toast.show = false, 3000)
}

const openAddModal = () => {
  editingId.value = null
  tariffForm.title = ''; tariffForm.price = ''; tariffForm.description = ''
  showForm.value = true
}
const editTariff = (t: any) => {
  editingId.value = t.id
  tariffForm.title = t.title
  tariffForm.price = String(t.price)
  tariffForm.description = t.description
  showForm.value = true
}
const closeForm = () => { showForm.value = false; editingId.value = null }

const loadRequests = async () => { requests.value = await $fetch('/api/requests') }
const loadTariffs  = async () => { tariffs.value  = await $fetch('/api/tariffs')  }
const load = async () => {
  loading.value = true
  await Promise.all([loadRequests(), loadTariffs()])
  loading.value = false
}

const createTariff = async () => {
  const result = tariffSchema.safeParse({
    title: tariffForm.title,
    price: Number(tariffForm.price),
    description: tariffForm.description
  })
  if (!result.success) {
    showToast(result.error.issues[0]?.message || 'Ошибка валидации', 'error')
    return
  }
  try {
    tariffLoading.value = true
    await $fetch('/api/tariffs', { method: 'POST', body: result.data })
    closeForm()
    await loadTariffs()
    showToast('Тариф сохранён')
  } catch {
    showToast('Ошибка при сохранении', 'error')
  } finally {
    tariffLoading.value = false
  }
}

const deleteTariff = async (id: number) => {
  if (!confirm('Удалить тариф?')) return
  await $fetch(`/api/tariffs/${id}`, { method: 'DELETE' })
  await loadTariffs()
  showToast('Тариф удалён')
}

const deleteRequest = async (id: number) => {
  if (!confirm('Удалить заявку?')) return
  await $fetch(`/api/requests/${id}`, { method: 'DELETE' })
  await loadRequests()
  showToast('Заявка удалена')
}

onMounted(load)
</script>

<style scoped>
/* ─── Layout ─── */
.adm-layout {
  display: flex;
  min-height: 100vh;
  background: #0b0b10;
  font-family: 'Syne', sans-serif;
}

/* ─── Sidebar ─── */
.adm-sidebar {
  width: 240px;
  min-height: 100vh;
  background: #111118;
  border-right: 1px solid rgba(255,255,255,.06);
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
  position: sticky;
  top: 0;
  height: 100vh;
}
.adm-sidebar-logo {
  padding: 24px 22px 20px;
  border-bottom: 1px solid rgba(255,255,255,.06);
}
.adm-logo-text {
  display: block;
  font-weight: 800;
  font-size: 14px;
  letter-spacing: .06em;
  text-transform: lowercase;
  color: #e8e7f2;
  margin-bottom: 3px;
}
.adm-logo-text span { color: #a78bfa; }
.adm-logo-sub {
  font-size: 10px;
  font-weight: 700;
  letter-spacing: .14em;
  text-transform: uppercase;
  color: #4a4960;
}

/* Nav */
.adm-nav { flex: 1; padding: 16px 10px; display: flex; flex-direction: column; gap: 3px; }
.adm-nav-section {
  font-size: 10px; font-weight: 700;
  letter-spacing: .15em; text-transform: uppercase;
  color: #4a4960; padding: 8px 12px 5px;
}
.adm-nav-item {
  display: flex; align-items: center; gap: 10px;
  padding: 10px 14px; border-radius: 11px;
  background: transparent; border: 1px solid transparent;
  color: #7b7a92; font-family: 'Syne', sans-serif;
  font-size: 14px; font-weight: 600;
  cursor: pointer; transition: all .2s; width: 100%;
  text-align: left;
}
.adm-nav-item:hover { background: rgba(255,255,255,.04); color: #e8e7f2; }
.adm-nav-item--active {
  background: rgba(139,92,246,.12) !important;
  color: #a78bfa !important;
  border-color: rgba(139,92,246,.2) !important;
}
.adm-nav-icon { width: 17px; height: 17px; flex-shrink: 0; }
.adm-nav-badge {
  margin-left: auto;
  background: #8B5CF6; color: #fff;
  font-size: 10px; font-weight: 800;
  padding: 2px 7px; border-radius: 20px;
}

/* Footer */
.adm-sidebar-footer { padding: 14px 10px; border-top: 1px solid rgba(255,255,255,.06); }
.adm-back-btn {
  display: flex; align-items: center; gap: 8px;
  padding: 10px 14px; border-radius: 11px;
  color: #7b7a92; text-decoration: none;
  font-size: 13px; font-weight: 600;
  transition: all .2s;
}
.adm-back-btn:hover { color: #e8e7f2; background: rgba(255,255,255,.04); }
.adm-back-btn svg { width: 15px; height: 15px; }

/* ─── Main ─── */
.adm-main { flex: 1; display: flex; flex-direction: column; min-width: 0; }

/* Topbar */
.adm-topbar {
  height: 60px;
  background: #111118;
  border-bottom: 1px solid rgba(255,255,255,.06);
  display: flex; align-items: center;
  justify-content: space-between;
  padding: 0 32px;
  position: sticky; top: 0; z-index: 10;
}
.adm-topbar-title { font-size: 16px; font-weight: 700; color: #e8e7f2; }
.adm-topbar-actions { display: flex; gap: 10px; }

/* Content */
.adm-content { flex: 1; padding: 28px 32px; }

/* ─── Buttons ─── */
.adm-btn-primary {
  display: inline-flex; align-items: center; gap: 7px;
  background: #8B5CF6; color: #fff; border: none;
  border-radius: 10px; padding: 9px 18px;
  font-family: 'Syne', sans-serif; font-size: 13px; font-weight: 700;
  cursor: pointer; transition: all .2s;
  box-shadow: 0 4px 14px rgba(139,92,246,.3);
}
.adm-btn-primary:hover:not(:disabled) {
  background: #a78bfa;
  box-shadow: 0 6px 20px rgba(139,92,246,.45);
}
.adm-btn-primary:disabled { opacity: .6; cursor: not-allowed; }

.adm-btn-ghost {
  background: #13131a; border: 1px solid rgba(255,255,255,.07);
  border-radius: 10px; padding: 9px 18px;
  color: #7b7a92; font-family: 'Syne', sans-serif;
  font-size: 13px; font-weight: 700;
  cursor: pointer; transition: all .2s;
}
.adm-btn-ghost:hover { border-color: rgba(255,255,255,.12); color: #e8e7f2; }

/* ─── Form card ─── */
.adm-form-card {
  background: #13131a;
  border-radius: 18px;
  border: 1px solid rgba(139,92,246,.22);
  padding: 28px;
  margin-bottom: 24px;
  box-shadow: 0 0 30px rgba(139,92,246,.07);
}
.adm-form-header {
  display: flex; align-items: center; justify-content: space-between;
  margin-bottom: 22px;
}
.adm-form-title { font-size: 16px; font-weight: 700; color: #e8e7f2; }
.adm-close-btn {
  width: 30px; height: 30px;
  border-radius: 8px; border: 1px solid rgba(255,255,255,.07);
  background: rgba(255,255,255,.04); color: #7b7a92;
  display: flex; align-items: center; justify-content: center;
  cursor: pointer; transition: all .2s;
}
.adm-close-btn:hover { color: #e8e7f2; border-color: rgba(255,255,255,.12); }
.adm-close-btn svg { width: 13px; height: 13px; }
.adm-form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 14px; }
.adm-field { display: flex; flex-direction: column; gap: 6px; margin-bottom: 14px; }
.adm-label {
  font-size: 11px; font-weight: 700;
  letter-spacing: .08em; text-transform: uppercase; color: #4a4960;
}
.adm-input :deep(input),
.adm-input :deep(textarea) {
  background: #1a1a24 !important;
  color: #e8e7f2 !important;
  border-color: rgba(255,255,255,.08) !important;
  font-family: 'Syne', sans-serif !important;
  font-size: 14px !important;
  border-radius: 10px !important;
}
.adm-input :deep(input::placeholder),
.adm-input :deep(textarea::placeholder) { color: #4a4960 !important; }
.adm-input :deep(input:focus),
.adm-input :deep(textarea:focus) {
  border-color: rgba(139,92,246,.4) !important;
  box-shadow: 0 0 0 3px rgba(139,92,246,.1) !important;
}
.adm-form-footer {
  display: flex; align-items: center; justify-content: flex-end; gap: 10px;
  padding-top: 18px; border-top: 1px solid rgba(255,255,255,.06);
}

/* ─── Tariff grid ─── */
.adm-tariff-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(270px, 1fr));
  gap: 18px;
}
.adm-tariff-card {
  background: #13131a;
  border-radius: 18px;
  border: 1px solid rgba(255,255,255,.06);
  padding: 26px 24px;
  transition: all .3s;
  position: relative; overflow: hidden;
}
.adm-tariff-card::before {
  content: '';
  position: absolute; top: 0; left: 0; right: 0; height: 2px;
  background: linear-gradient(90deg, transparent, #8B5CF6, transparent);
  opacity: 0; transition: opacity .3s;
}
.adm-tariff-card:hover { border-color: rgba(139,92,246,.28); transform: translateY(-2px); box-shadow: 0 12px 36px rgba(0,0,0,.3); }
.adm-tariff-card:hover::before { opacity: 1; }
.adm-tariff-card--premium {
  background: linear-gradient(135deg, rgba(109,40,217,.1) 0%, #13131a 55%);
  border-color: rgba(139,92,246,.2);
}
.adm-tariff-card--premium::before { opacity: .5; }

.adm-tariff-badge {
  display: inline-flex; align-items: center; justify-content: center;
  width: 34px; height: 34px; border-radius: 9px;
  background: rgba(139,92,246,.12); color: #a78bfa;
  font-size: 11px; font-weight: 800; margin-bottom: 14px;
}
.adm-tariff-badge--premium { background: #8B5CF6; color: #fff; }

.adm-tariff-name {
  font-family: 'Playfair Display', serif;
  font-size: 26px; font-weight: 700; color: #e8e7f2; margin-bottom: 8px;
}
.adm-tariff-desc { font-size: 13px; color: #7b7a92; line-height: 1.6; margin-bottom: 16px; }
.adm-tariff-price {
  font-family: 'Playfair Display', serif;
  font-size: 22px; font-weight: 700;
  color: #a78bfa; font-style: italic; margin-bottom: 18px;
}
.adm-tariff-price span { font-family: 'Syne', sans-serif; font-style: normal; font-size: 13px; color: #4a4960; }
.adm-tariff-actions { display: flex; gap: 8px; padding-top: 14px; border-top: 1px solid rgba(255,255,255,.05); }

/* Add card */
.adm-tariff-add {
  background: rgba(139,92,246,.06);
  border: 1px dashed rgba(139,92,246,.25);
  border-radius: 18px;
  display: flex; align-items: center; justify-content: center;
  flex-direction: column; gap: 10px;
  min-height: 160px; cursor: pointer;
  transition: all .25s;
  color: #a78bfa; font-size: 14px; font-weight: 700;
}
.adm-tariff-add:hover { background: rgba(139,92,246,.1); border-color: rgba(139,92,246,.4); }
.adm-add-icon {
  width: 42px; height: 42px; border-radius: 12px;
  background: rgba(139,92,246,.12);
  display: flex; align-items: center; justify-content: center;
  color: #a78bfa;
}
.adm-add-icon svg { width: 20px; height: 20px; }

/* Action buttons */
.adm-action-btn {
  width: 30px; height: 30px; border-radius: 8px;
  border: 1px solid rgba(255,255,255,.06);
  background: transparent; color: #4a4960;
  display: flex; align-items: center; justify-content: center;
  cursor: pointer; transition: all .2s;
}
.adm-action-btn:hover { border-color: rgba(255,255,255,.1); color: #e8e7f2; background: rgba(255,255,255,.04); }
.adm-action-btn--danger:hover { border-color: rgba(239,68,68,.4); color: #f87171; background: rgba(239,68,68,.08); }
.adm-action-btn svg { width: 13px; height: 13px; }

/* ─── Table ─── */
.adm-table-wrap {
  background: #13131a;
  border-radius: 18px;
  border: 1px solid rgba(255,255,255,.06);
  overflow: hidden; overflow-x: auto;
}
.adm-table { width: 100%; border-collapse: collapse; }
.adm-table thead tr { border-bottom: 1px solid rgba(255,255,255,.06); }
.adm-table th {
  padding: 13px 18px; text-align: left;
  font-size: 10px; font-weight: 700;
  letter-spacing: .1em; text-transform: uppercase;
  color: #4a4960; white-space: nowrap;
}
.adm-table-row { border-bottom: 1px solid rgba(255,255,255,.04); transition: background .15s; cursor: default; }
.adm-table-row:last-child { border-bottom: none; }
.adm-table-row:hover { background: rgba(255,255,255,.02); }
.adm-table td { padding: 14px 18px; font-size: 14px; color: #e8e7f2; vertical-align: middle; }

.adm-td-name { display: flex; align-items: center; gap: 10px; font-weight: 600; white-space: nowrap; }
.adm-avatar {
  width: 32px; height: 32px; border-radius: 9px;
  background: rgba(139,92,246,.12);
  border: 1px solid rgba(139,92,246,.2);
  display: flex; align-items: center; justify-content: center;
  font-size: 11px; font-weight: 800; color: #a78bfa; flex-shrink: 0;
}
.adm-td-muted { color: #7b7a92; font-size: 13px; }
.adm-td-msg { max-width: 220px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; color: #7b7a92; font-size: 13px; }
.adm-td-date { color: #4a4960; font-size: 12px; white-space: nowrap; }

/* ─── Empty ─── */
.adm-empty {
  display: flex; flex-direction: column; align-items: center;
  gap: 12px; padding: 80px 20px; text-align: center;
}
.adm-empty-icon {
  width: 52px; height: 52px; border-radius: 14px;
  background: rgba(139,92,246,.1); color: #a78bfa;
  display: flex; align-items: center; justify-content: center; margin-bottom: 4px;
}
.adm-empty-icon svg { width: 24px; height: 24px; }
.adm-empty-title { font-size: 16px; font-weight: 700; color: #e8e7f2; }
.adm-empty-sub  { font-size: 14px; color: #7b7a92; }

/* ─── Loader ─── */
.adm-loader {
  display: inline-block;
  width: 16px; height: 16px;
  border: 2px solid rgba(255,255,255,.3);
  border-top-color: #fff;
  border-radius: 50%;
  animation: spin .7s linear infinite;
}
.adm-loader--lg { width: 28px; height: 28px; border-width: 3px; }
@keyframes spin { to { transform: rotate(360deg); } }

/* ─── Toast ─── */
.adm-toast {
  position: fixed;
  bottom: 28px; right: 28px;
  background: #1d1d2a;
  border: 1px solid rgba(255,255,255,.1);
  border-radius: 14px; padding: 13px 20px;
  display: flex; align-items: center; gap: 10px;
  font-size: 14px; font-weight: 600; color: #e8e7f2;
  box-shadow: 0 16px 48px rgba(0,0,0,.4);
  z-index: 999;
  transform: translateY(60px); opacity: 0;
  transition: all .35s cubic-bezier(.34,1.56,.64,1);
  pointer-events: none;
}
.adm-toast--show { transform: translateY(0); opacity: 1; pointer-events: all; }
.adm-toast-dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }
.adm-toast-dot--success { background: #4ade80; }
.adm-toast-dot--error   { background: #f87171; }

@media (max-width: 768px) {
  .adm-sidebar { display: none; }
  .adm-content { padding: 20px; }
  .adm-topbar  { padding: 0 20px; }
  .adm-form-grid { grid-template-columns: 1fr; }
}
</style>
