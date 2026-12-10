<!-- src/App.vue -->
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import axios from 'axios'

interface SignalBreakdown {
  handle_score?: number
  email_score?: number
  credential_score?: number
  telemetry_score?: number
  dampened?: boolean
  reasons?: string[]
  [key: string]: unknown
}

interface AccountItem {
  id: number
  username: string
  email: string
  password: string
  verdict: string
  risk_score: number
  matched_username: string | null
  matched_account_id: number | null
  signals: SignalBreakdown
  review_status: string
  client_ip: string
  user_agent: string
  created_at: string | null
}

// Configure remote API endpoints
const env = import.meta.env as ImportMetaEnv & { VITE_API_URL?: string }
const RAW_BASE = (
  env.VITE_APP_API_URL ||
  env.VITE_API_URL ||
  'http://localhost:8000'
).replace(/\/$/, '')
const API_BASE = `${RAW_BASE}/items`

const accounts = ref<AccountItem[]>([])
const selectedAccount = ref<AccountItem | null>(null)
const form = ref({ 
  id: null as number | null, 
  username: '', 
  email: '', 
  password: '',
})

const telemetryMode = ref<'default' | 'shared_wifi' | 'attacker' | 'custom'>('default')
const customIp = ref('198.51.100.10')
const customUa = ref('Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)')

const searchQuery = ref('')
const verdictFilter = ref<'ALL' | 'AUTHENTIC' | 'SUSPICIOUS_LOOKALIKE' | 'COORDINATED_CLONE'>('ALL')

const isEditing = ref(false)
const isLoading = ref(false)
const errorMessage = ref('')
const statusMessage = ref('')

const stats = computed(() => {
  const total = accounts.value.length
  const authentic = accounts.value.filter((a) => a.verdict === 'AUTHENTIC').length
  const suspicious = accounts.value.filter((a) => a.verdict === 'SUSPICIOUS_LOOKALIKE').length
  const clones = accounts.value.filter((a) => a.verdict === 'COORDINATED_CLONE').length
  return { total, authentic, suspicious, clones }
})

const filteredAccounts = computed(() => {
  if (verdictFilter.value === 'ALL') {
    return accounts.value
  }
  return accounts.value.filter((a) => a.verdict === verdictFilter.value)
})

function buildTelemetryHeaders(): Record<string, string> {
  if (telemetryMode.value === 'shared_wifi') {
    return {
      'X-Simulated-IP': '198.51.100.10',
      'X-Simulated-UA': 'Mozilla/5.0 (iPhone; CPU iPhone OS 18_0 like Mac OS X)',
    }
  }
  if (telemetryMode.value === 'attacker') {
    return {
      'X-Simulated-IP': '198.51.100.10',
      'X-Simulated-UA': 'HeadlessChrome/131.0 AutomatedBot/1.0'
    }
  }
  if (telemetryMode.value === 'custom') {
    const headers: Record<string, string> = {}
    if (customIp.value.trim()) headers['X-Simulated-IP'] = customIp.value.trim()
    if (customUa.value.trim()) headers['X-Simulated-UA'] = customUa.value.trim()
    return headers
  }
  return {}
}

function getErrorDetail(error: unknown): string {
  if (axios.isAxiosError(error)) {
    const detail = error.response?.data?.detail
    if (typeof detail === 'string') return detail
    if (detail) return JSON.stringify(detail)
    return error.message
  }
  return String(error)
}

// Fetch all existing accounts (READ)
async function loadAccounts() {
  try {
    isLoading.value = true
    errorMessage.value = ''
    const trimmed = searchQuery.value.trim()
    const url = trimmed ? `${API_BASE}/search/${encodeURIComponent(trimmed)}` : `${API_BASE}/`
    const response = await axios.get<AccountItem[]>(url)
    accounts.value = response.data
    if (selectedAccount.value) {
      const refreshed = accounts.value.find((a) => a.id === selectedAccount.value?.id)
      if (refreshed) selectedAccount.value = refreshed
    } else if (accounts.value.length > 0) {
      selectedAccount.value = accounts.value[0] ?? null
    }
  } catch (error) {
    errorMessage.value = `Load failed: ${getErrorDetail(error)}`
  } finally {
    isLoading.value = false
  }
}

// Create new accounts (CREATE)
async function createAccounts() {
  try {
    isLoading.value = true
    errorMessage.value = ''
    statusMessage.value = ''
    const response = await axios.post<AccountItem>(
      `${API_BASE}/`,
      {
        username: form.value.username,
        email: form.value.email,
        password: form.value.password,
      },
      { headers: buildTelemetryHeaders() }
    )
    selectedAccount.value = response.data
    statusMessage.value = `Registered "${response.data.username}" - Verdict: ${formatVerdict(response.data.verdict)} (Risk ${response.data.risk_score}/100)`
    resetForm()
    await loadAccounts()
  } catch (error) {
    errorMessage.value = `Registration failed: ${getErrorDetail(error)}`
  } finally {
    isLoading.value = false
  }
}

// Update existing account (UPDATE)
async function updateAccounts() {
  if (form.value.id === null) return
  try {
    isLoading.value = true
    errorMessage.value = ''
    statusMessage.value = ''
    const response = await axios.put<AccountItem>(`${API_BASE}/${form.value.id}`, {
      username: form.value.username,
      email: form.value.email,
      password: form.value.password,
    })
    selectedAccount.value = response.data
    statusMessage.value = `Updated account #${response.data.id}.`
    resetForm()
    await loadAccounts()
  } catch (error) {
    errorMessage.value = `Update failed: ${getErrorDetail(error)}`
  } finally {
    isLoading.value = false
  }
}

async function overrideVerdict(account: AccountItem, verdict: string, reviewStatus: string) {
  try {
    errorMessage.value = ''
    const response = await axios.patch<AccountItem>(`${API_BASE}/${account.id}/review`, {
      verdict,
      review_status: reviewStatus,
    })
    selectedAccount.value = response.data
    statusMessage.value = `Override saved for "${account.username}" (${reviewStatus.replace('_', ' ')}).`
    await loadAccounts()
  } catch (error) {
    errorMessage.value = `Review update failed: ${getErrorDetail(error)}`
  }
}

// Delete account (DELETE)
async function deleteAccounts(id: number) {
  try {
    errorMessage.value = ''
    statusMessage.value = ''
    await axios.delete(`${API_BASE}/${id}`)
    if (selectedAccount.value?.id === id) {
      selectedAccount.value = null
    }
    statusMessage.value = `Deleted account #${id}`
    await loadAccounts()
  } catch (error) {
    errorMessage.value = `Delete failed: ${getErrorDetail(error)}`
  }
}

// Prepare form for editing
function editAccounts(account: AccountItem) {
  form.value = {
    id: account.id,
    username: account.username,
    email: account.email,
    password: account.password,
  }
  isEditing.value = true
}

// Reset form
function resetForm() {
  form.value = { id: null, username: '', email: '', password: '' }
  isEditing.value = false
}

function applyPreset(preset: 'original' | 'housemate' | 'clone') {
  isEditing.value = false
  if (preset === 'original') {
    form.value = {
      id: null,
      username: 'alice_dublin',
      email: 'alice.dublin@gmail.com',
      password: 'UniqueOriginalPass!99',
    }
    telemetryMode.value = 'shared_wifi'
  } else if (preset === 'housemate') {
    form.value = {
      id: null,
      username: 'bob_galway',
      email: 'bob.galway@gmail.com',
      password: 'CompletelyDifferent!42',
    }
    telemetryMode.value = 'shared_wifi'
  } else {
    form.value = {
      id: null,
      username: '4l1ce_dublin_official',
      email: 'alice.dublin+clone@gmail.com',
      password: 'UniqueOriginalPass!99',
    }
    telemetryMode.value = 'attacker'
  }
}

function formatVerdict(verdict: string): string {
  return verdict.replace(/_/g, ' ')
}

function verdictClass(verdict: string): string {
  if (verdict === 'COORDINATED_CLONE') return 'badge-clone'
  if (verdict === 'SUSPICIOUS_LOOKALIKE') return 'badge-suspicious'
  return 'badge-authentic'
}

onMounted(loadAccounts)
</script>

<template>
  <div class="dashboard">
    <header class="topbar">
      <div>
        <h1>Clone Catcher</h1>
        <p class="subtitle">Multi-Signal Account Clone &amp; Sybil Detection Console</p>
      </div>
      <div class="api-pill" :title="RAW_BASE">
        <span class="dot"></span>
        Connected: {{ RAW_BASE }}
      </div>
    </header>

    <!-- Summary Metrics -->
    <section class="stats-grid">
      <div class="stat-card">
        <span class="stat-label">Total Accounts</span>
        <strong class="stat-value">{{ stats.total }}</strong>
      </div>
      <div class="stat-card authentic">
        <span class="stat-label">Authentic</span>
        <strong class="stat-value">{{ stats.authentic }}</strong>
      </div>
      <div class="stat-card suspicious">
        <span class="stat-label">Suspicious Lookalikes</span>
        <strong class="stat-value">{{ stats.suspicious }}</strong>
      </div>
      <div class="stat-card clone">
        <span class="stat-label">Coordinated Clones</span>
        <strong class="stat-value">{{ stats.clones }}</strong>
      </div>
    </section>

    <!-- Feedback Banners -->
    <div v-if="errorMessage" class="banner error">{{ errorMessage }}</div>
    <div v-if="statusMessage" class="banner success">{{ statusMessage }}</div>

    <!-- Main Two-Column Workspace -->
    <section class="workspace-grid">
      <!-- Registration & Simulation Form -->
      <div class="panel">
        <div class="panel-header">
          <h2>{{ isEditing ? `Edit Account #${form.id}` : 'Register & Analyze Account' }}</h2>
          <div class="preset-row" v-if="!isEditing">
            <button type="button" class="btn-chip" @click="applyPreset('original')">
              1. Seed Original
            </button>
            <button type="button" class="btn-chip" @click="applyPreset('housemate')">
              2. Shared Wi-Fi User
            </button>
            <button type="button" class="btn-chip" @click="applyPreset('clone')">
              3. Sybil Clone Attack
            </button>
          </div>
        </div>

        <form @submit.prevent="isEditing ? updateAccounts() : createAccounts()" class="account-form">
          <label>
            Username Handle
            <input v-model="form.username" placeholder="e.g. alice_dublin" required />
          </label>
          <label>
            Email Address
            <input v-model="form.email" type="email" placeholder="e.g. alice@gmail.com" required />
          </label>
          <label>
            Password
            <input
              v-model="form.password"
              type="password"
              placeholder="Credential fingerprint input"
              required
            />
          </label>

          <div v-if="!isEditing" class="telemetry-box">
            <label>
              Network &amp; Device Telemetry Simulation
              <select v-model="telemetryMode">
                <option value="default">Live Browser Telemetry (Default)</option>
                <option value="shared_wifi">Shared Household / Campus Wi-Fi (198.51.100.10)</option>
                <option value="attacker">Coordinated Bot / Attacker IP (198.51.100.10)</option>
                <option value="custom">Custom IP &amp; User-Agent Headers</option>
              </select>
            </label>

            <div v-if="telemetryMode === 'custom'" class="custom-telemetry">
              <input v-model="customIp" placeholder="X-Simulated-IP (e.g. 203.0.113.42)" />
              <input v-model="customUa" placeholder="X-Simulated-UA" />
            </div>
          </div>

          <div class="form-actions">
            <button type="submit" class="btn-primary" :disabled="isLoading">
              {{ isEditing ? 'Save Changes' : 'Analyze & Register' }}
            </button>
            <button type="button" v-if="isEditing" class="btn-secondary" @click="resetForm">
              Cancel
            </button>
          </div>
        </form>
      </div>

      <!-- Signal Breakdown Inspector -->
      <div class="panel">
        <div class="panel-header">
          <h2>Signal Breakdown Inspector</h2>
          <span
            v-if="selectedAccount"
            class="badge"
            :class="verdictClass(selectedAccount.verdict)"
          >
            {{ formatVerdict(selectedAccount.verdict) }}
          </span>
        </div>

        <div v-if="selectedAccount" class="inspector-body">
          <div class="inspector-top">
            <div>
              <div class="inspect-handle">@{{ selectedAccount.username }}</div>
              <div class="inspect-meta">
                {{ selectedAccount.email }} &bull; IP: <code>{{ selectedAccount.client_ip }}</code>
              </div>
              <div v-if="selectedAccount.matched_username" class="match-callout">
                Closest Reference Account:
                <strong>@{{ selectedAccount.matched_username }}</strong>
                (ID #{{ selectedAccount.matched_account_id }})
              </div>
            </div>

            <div class="risk-dial" :class="verdictClass(selectedAccount.verdict)">
              <span class="risk-num">{{ selectedAccount.risk_score }}</span>
              <span class="risk-max">/ 100</span>
            </div>
          </div>

          <div v-if="selectedAccount.signals?.dampened" class="dampened-note">
            Shared-Wi-Fi Dampening Active: Matching IP was down-weighted because handle, email,
            and password are distinct.
          </div>

          <div class="signal-bars">
            <div class="signal-row">
              <span>Handle / Homoglyph Similarity</span>
              <strong>{{ selectedAccount.signals?.handle_score ?? 0 }} pts</strong>
            </div>
            <div class="signal-row">
              <span>Email Canonicalization &amp; Alias</span>
              <strong>{{ selectedAccount.signals?.email_score ?? 0 }} pts</strong>
            </div>
            <div class="signal-row">
              <span>Credential Reuse Fingerprint</span>
              <strong>{{ selectedAccount.signals?.credential_score ?? 0 }} pts</strong>
            </div>
            <div class="signal-row">
              <span>Network Telemetry &amp; Burst Velocity</span>
              <strong>{{ selectedAccount.signals?.telemetry_score ?? 0 }} pts</strong>
            </div>
          </div>

          <div class="reasons-box">
            <h3>Detection Evidence</h3>
            <ul v-if="selectedAccount.signals?.reasons?.length">
              <li v-for="(reason, idx) in selectedAccount.signals.reasons" :key="idx">
                {{ reason }}
              </li>
            </ul>
            <p v-else class="muted">No anomalous clone indicators triggered.</p>
          </div>

          <div class="review-bar">
            <span>Analyst Review ({{ selectedAccount.review_status }}):</span>
            <button
              type="button"
              class="btn-approve"
              @click="overrideVerdict(selectedAccount, 'AUTHENTIC', 'VERIFIED_REAL')"
            >
              Verify Real
            </button>
            <button
              type="button"
              class="btn-flag"
              @click="overrideVerdict(selectedAccount, 'COORDINATED_CLONE', 'CONFIRMED_CLONE')"
            >
              Confirm Clone
            </button>
          </div>
        </div>

        <p v-else class="muted">
          Register an account or click any row in the PostgreSQL registry below to inspect its
          multi-signal risk breakdown.
        </p>
      </div>
    </section>

    <!-- PostgreSQL Account Registry Table -->
    <section class="panel table-panel">
      <div class="table-toolbar">
        <h2>PostgreSQL Account Registry ({{ filteredAccounts.length }})</h2>

        <div class="toolbar-controls">
          <input
            v-model="searchQuery"
            @input="loadAccounts"
            placeholder="Search username or email..."
            class="search-input"
          />
          <select v-model="verdictFilter" class="filter-select">
            <option value="ALL">All Verdicts</option>
            <option value="AUTHENTIC">Authentic Only</option>
            <option value="SUSPICIOUS_LOOKALIKE">Suspicious Lookalikes</option>
            <option value="COORDINATED_CLONE">Coordinated Clones</option>
          </select>
        </div>
      </div>

      <div class="table-wrapper">
        <table>
          <thead>
            <tr>
              <th>ID</th>
              <th>Account</th>
              <th>Verdict</th>
              <th>Risk</th>
              <th>Matched Handle</th>
              <th>Telemetry</th>
              <th>Review</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="a in filteredAccounts"
              :key="a.id"
              :class="{ selected: selectedAccount?.id === a.id }"
              @click="selectedAccount = a"
            >
              <td>#{{ a.id }}</td>
              <td>
                <strong>{{ a.username }}</strong>
                <div class="cell-sub">{{ a.email }}</div>
              </td>
              <td>
                <span class="badge" :class="verdictClass(a.verdict)">
                  {{ formatVerdict(a.verdict) }}
                </span>
              </td>
              <td>
                <strong>{{ a.risk_score }}</strong>/100
              </td>
              <td>
                <span v-if="a.matched_username">@{{ a.matched_username }}</span>
                <span v-else class="muted">—</span>
              </td>
              <td>
                <code>{{ a.client_ip }}</code>
                <div class="cell-sub ua-truncate" :title="a.user_agent">{{ a.user_agent }}</div>
              </td>
              <td>
                <span class="review-tag">{{ a.review_status }}</span>
              </td>
              <td class="actions-cell" @click.stop>
                <button type="button" class="btn-small" @click="selectedAccount = a">Inspect</button>
                <button type="button" class="btn-small" @click="editAccounts(a)">Edit</button>
                <button type="button" class="btn-small danger" @click="deleteAccounts(a.id)">
                  Delete
                </button>
              </td>
            </tr>
            <tr v-if="filteredAccounts.length === 0">
              <td colspan="8" class="empty-row">
                No accounts match the current filter. Use the presets above to test detection.
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>
  </div>
</template>

<style scoped>
.dashboard {
  max-width: 1180px;
  margin: 0 auto;
  padding: 24px 16px 48px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  color: #0f172a;
}

.topbar {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}

.topbar h1 {
  margin: 0;
  font-size: 1.75rem;
}

.subtitle {
  margin: 4px 0 0;
  color: #475569;
  font-size: 0.95rem;
}

.api-pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: #f1f5f9;
  border: 1px solid #cbd5e1;
  padding: 6px 12px;
  border-radius: 999px;
  font-size: 0.8rem;
  color: #334155;
}

.dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #16a34a;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 12px;
  margin-bottom: 18px;
}

.stat-card {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-left: 4px solid #64748b;
  border-radius: 8px;
  padding: 14px 16px;
}

.stat-card.authentic {
  border-left-color: #16a34a;
}

.stat-card.suspicious {
  border-left-color: #d97706;
}

.stat-card.clone {
  border-left-color: #dc2626;
}

.stat-label {
  display: block;
  font-size: 0.8rem;
  color: #64748b;
  margin-bottom: 4px;
}

.stat-value {
  font-size: 1.5rem;
}

.banner {
  padding: 10px 14px;
  border-radius: 8px;
  margin-bottom: 16px;
  font-size: 0.9rem;
}

.banner.error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
}

.banner.success {
  background: #f0fdf4;
  border: 1px solid #bbf7d0;
  color: #166534;
}

.workspace-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 16px;
  margin-bottom: 20px;
}

.panel {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 18px;
  box-shadow: 0 1px 2px rgba(15, 23, 42, 0.04);
}

.panel-header {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  margin-bottom: 14px;
}

.panel-header h2,
.table-toolbar h2 {
  margin: 0;
  font-size: 1.1rem;
}

.preset-row {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.btn-chip {
  background: #f8fafc;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  padding: 4px 8px;
  font-size: 0.75rem;
  cursor: pointer;
  color: #1e293b;
}

.btn-chip:hover {
  background: #e2e8f0;
}

.account-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.account-form label {
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 0.85rem;
  font-weight: 600;
  color: #334155;
}

input,
select {
  padding: 8px 10px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 0.9rem;
  font-weight: 400;
}

.telemetry-box {
  background: #f8fafc;
  border: 1px dashed #cbd5e1;
  border-radius: 8px;
  padding: 10px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.custom-telemetry {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
}

.form-actions {
  display: flex;
  gap: 8px;
}

.btn-primary {
  background: #2563eb;
  color: #ffffff;
  border: none;
  border-radius: 6px;
  padding: 9px 14px;
  font-weight: 600;
  cursor: pointer;
}

.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-secondary {
  background: #e2e8f0;
  color: #1e293b;
  border: none;
  border-radius: 6px;
  padding: 9px 14px;
  cursor: pointer;
}

.inspector-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
  margin-bottom: 12px;
}

.inspect-handle {
  font-size: 1.15rem;
  font-weight: 700;
}

.inspect-meta {
  font-size: 0.85rem;
  color: #475569;
  margin-top: 2px;
}

.match-callout {
  margin-top: 6px;
  font-size: 0.85rem;
  background: #fffbeb;
  border: 1px solid #fde68a;
  color: #92400e;
  padding: 4px 8px;
  border-radius: 6px;
  display: inline-block;
}

.risk-dial {
  text-align: center;
  padding: 8px 12px;
  border-radius: 8px;
  min-width: 74px;
}

.risk-num {
  font-size: 1.4rem;
  font-weight: 800;
}

.risk-max {
  display: block;
  font-size: 0.7rem;
}

.dampened-note {
  background: #eff6ff;
  border: 1px solid #bfdbfe;
  color: #1e40af;
  padding: 8px 10px;
  border-radius: 6px;
  font-size: 0.82rem;
  margin-bottom: 12px;
}

.signal-bars {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 12px;
}

.signal-row {
  display: flex;
  justify-content: space-between;
  background: #f8fafc;
  padding: 6px 10px;
  border-radius: 6px;
  font-size: 0.85rem;
}

.reasons-box h3 {
  margin: 0 0 6px;
  font-size: 0.88rem;
  color: #334155;
}

.reasons-box ul {
  margin: 0;
  padding-left: 18px;
  font-size: 0.85rem;
  color: #1e293b;
}

.review-bar {
  margin-top: 14px;
  padding-top: 12px;
  border-top: 1px solid #e2e8f0;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  font-size: 0.85rem;
}

.btn-approve {
  background: #16a34a;
  color: #ffffff;
  border: none;
  border-radius: 6px;
  padding: 5px 10px;
  font-size: 0.8rem;
  cursor: pointer;
}

.btn-flag {
  background: #dc2626;
  color: #ffffff;
  border: none;
  border-radius: 6px;
  padding: 5px 10px;
  font-size: 0.8rem;
  cursor: pointer;
}

.badge {
  display: inline-block;
  padding: 3px 8px;
  border-radius: 999px;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.02em;
}

.badge-authentic {
  background: #dcfce7;
  color: #166534;
}

.badge-suspicious {
  background: #fef3c7;
  color: #92400e;
}

.badge-clone {
  background: #fee2e2;
  color: #991b1b;
}

.table-toolbar {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 12px;
}

.toolbar-controls {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.search-input {
  min-width: 220px;
}

.table-wrapper {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.88rem;
}

th,
td {
  text-align: left;
  padding: 10px 8px;
  border-bottom: 1px solid #e2e8f0;
  vertical-align: middle;
}

th {
  background: #f8fafc;
  color: #475569;
  font-weight: 600;
}

tbody tr {
  cursor: pointer;
}

tbody tr:hover {
  background: #f8fafc;
}

tbody tr.selected {
  background: #eff6ff;
}

.cell-sub {
  font-size: 0.78rem;
  color: #64748b;
}

.ua-truncate {
  max-width: 160px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.review-tag {
  font-size: 0.75rem;
  background: #f1f5f9;
  padding: 2px 6px;
  border-radius: 4px;
  color: #334155;
}

.actions-cell {
  white-space: nowrap;
}

.btn-small {
  background: #f1f5f9;
  border: 1px solid #cbd5e1;
  border-radius: 5px;
  padding: 4px 8px;
  font-size: 0.78rem;
  margin-right: 4px;
  cursor: pointer;
}

.btn-small.danger {
  color: #b91c1c;
  border-color: #fecaca;
  background: #fef2f2;
}

.empty-row {
  text-align: center;
  color: #64748b;
  padding: 20px;
}

.muted {
  color: #64748b;
  font-size: 0.88rem;
}
</style>
