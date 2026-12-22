<script setup>
import { ref, nextTick, onMounted, onUnmounted, watch } from 'vue'
import { useRoute } from 'vue-router'
import { Headset, X, Send, Mic, Square, Check, Link as LinkIcon, Download } from 'lucide-vue-next'

const TOKEN_KEY = 'inventory_token'
const PERM_KEY = 'inventory_permissions'
const API_BASE = import.meta.env.VITE_API_URL || ''

const route = useRoute()
const isAktif = ref(false)
const isOpen = ref(false)
const isLoading = ref(false)
const inputText = ref('')
const messages = ref([
  {
    id: 'welcome',
    role: 'asisten',
    text: 'Halo! Saya Asisten Tiara. Tanyakan data nota, stok, kas, atau minta catat transaksi — semua perubahan akan dipratinjau dulu sebelum disimpan.',
  },
])

const chatBodyRef = ref(null)
const isRecording = ref(false)
const voiceMode = ref('mediarecorder') // 'mediarecorder' atau fallback 'webspeech'
let mediaRecorder = null
let audioChunks = []
let speechRec = null

const getToken = () => localStorage.getItem(TOKEN_KEY) || ''
const getPermissions = () => {
  try {
    return JSON.parse(localStorage.getItem(PERM_KEY) || '[]')
  } catch {
    return []
  }
}

const scrollToBottom = async () => {
  await nextTick()
  if (chatBodyRef.value) {
    chatBodyRef.value.scrollTop = chatBodyRef.value.scrollHeight
  }
}

const checkStatus = async () => {
  const token = getToken()
  if (!token || route.path === '/login') {
    isAktif.value = false
    return
  }
  try {
    const res = await fetch(`${API_BASE}/api/asisten/status`, {
      headers: { Authorization: `Bearer ${token}` },
    })
    if (res.ok) {
      const data = await res.json()
      isAktif.value = Boolean(data.aktif)
    } else {
      isAktif.value = false
    }
  } catch {
    isAktif.value = false
  }
}

const pushMessage = (msg) => {
  messages.value.push({ id: `${Date.now()}-${Math.random()}`, ...msg })
  scrollToBottom()
}

const handleAsistenPayload = (data) => {
  if (data.transkrip) {
    pushMessage({ role: 'user', text: `🎤 "${data.transkrip}"` })
  }
  pushMessage({
    role: 'asisten',
    text: data.pesan || data.error || 'Tidak ada respons.',
    status: data.status || '',
    pendingId: data.status === 'dipratinjau' ? data.pending_id || '' : '',
    pendingDone: false,
    tombol: Array.isArray(data.tombol) ? data.tombol : [],
    fileName: data.file_name || '',
    fileMime: data.file_mime || '',
    fileBase64: data.file_base64 || '',
  })
}

const kirimPesan = async (teksOverride = null) => {
  const teks = (teksOverride !== null ? teksOverride : inputText.value).trim()
  if (!teks || isLoading.value) return
  if (teksOverride === null) inputText.value = ''

  pushMessage({ role: 'user', text: teks })
  isLoading.value = true
  try {
    const res = await fetch(`${API_BASE}/api/asisten/pesan`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${getToken()}`,
      },
      body: JSON.stringify({ pesan: teks }),
    })
    const data = await res.json().catch(() => ({ error: 'Respons server tidak valid' }))
    if (!res.ok) {
      pushMessage({ role: 'asisten', text: data.error || 'Terjadi kesalahan saat menghubungi Asisten.' })
    } else {
      handleAsistenPayload(data)
    }
  } catch {
    pushMessage({ role: 'asisten', text: 'Gagal terhubung ke server Asisten.' })
  } finally {
    isLoading.value = false
  }
}

const konfirmasiPending = async (msg, aksi) => {
  if (!msg.pendingId || msg.pendingDone || isLoading.value) return
  msg.pendingDone = true
  isLoading.value = true
  try {
    const res = await fetch(`${API_BASE}/api/asisten/konfirmasi/${msg.pendingId}`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${getToken()}`,
      },
      body: JSON.stringify({ aksi }),
    })
    const data = await res.json().catch(() => ({ error: 'Respons server tidak valid' }))
    handleAsistenPayload(data)
  } catch {
    pushMessage({ role: 'asisten', text: 'Gagal memproses konfirmasi.' })
  } finally {
    isLoading.value = false
  }
}

const pilihTombolCepat = (msg, btn) => {
  msg.tombol = []
  kirimPesan(btn.nilai)
}

const unduhFile = (msg) => {
  if (!msg.fileBase64) return
  try {
    const bin = atob(msg.fileBase64)
    const bytes = new Uint8Array(bin.length)
    for (let i = 0; i < bin.length; i++) bytes[i] = bin.charCodeAt(i)
    const blob = new Blob([bytes], { type: msg.fileMime || 'application/octet-stream' })
    const url = URL.createObjectURL(blob)
    const a = document.createElement('a')
    a.href = url
    a.download = msg.fileName || 'export.xlsx'
    document.body.appendChild(a)
    a.click()
    a.remove()
    URL.revokeObjectURL(url)
  } catch {
    pushMessage({ role: 'asisten', text: 'Gagal mengunduh file.' })
  }
}

const hubungkanTelegram = async () => {
  if (isLoading.value) return
  isLoading.value = true
  try {
    const res = await fetch(`${API_BASE}/api/asisten/telegram/kode`, {
      method: 'POST',
      headers: { Authorization: `Bearer ${getToken()}` },
    })
    const data = await res.json().catch(() => ({}))
    if (!res.ok) {
      pushMessage({ role: 'asisten', text: data.error || 'Gagal membuat kode hubung Telegram.' })
    } else {
      pushMessage({
        role: 'asisten',
        text: `Kode hubung Telegram Anda: ${data.kode}\n\n${data.instruksi}`,
      })
    }
  } catch {
    pushMessage({ role: 'asisten', text: 'Gagal menghubungi server untuk kode Telegram.' })
  } finally {
    isLoading.value = false
  }
}

const kirimAudioBlob = async (blob, mime) => {
  if (blob.size > 2 * 1024 * 1024) {
    pushMessage({ role: 'asisten', text: 'Rekaman suara melebihi batas 2 MB. Coba bicara lebih singkat.' })
    return
  }
  isLoading.value = true
  try {
    const ext = mime.includes('ogg') ? 'ogg' : mime.includes('mp4') ? 'm4a' : 'webm'
    const formData = new FormData()
    formData.append('audio', blob, `rekaman.${ext}`)
    const res = await fetch(`${API_BASE}/api/asisten/suara`, {
      method: 'POST',
      headers: { Authorization: `Bearer ${getToken()}` },
      body: formData,
    })
    const data = await res.json().catch(() => ({ error: 'Gagal membaca respons audio' }))
    if (res.status === 400 || res.status === 415) {
      voiceMode.value = 'webspeech'
      pushMessage({ role: 'asisten', text: 'Format rekaman browser tidak didukung server; beralih otomatis ke pengenalan suara browser.' })
    } else if (!res.ok) {
      pushMessage({ role: 'asisten', text: data.error || 'Gagal memproses rekaman suara.' })
    } else {
      handleAsistenPayload(data)
    }
  } catch {
    pushMessage({ role: 'asisten', text: 'Gagal mengirim rekaman suara.' })
  } finally {
    isLoading.value = false
  }
}

const mulaiWebSpeech = () => {
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition
  if (!SR) {
    pushMessage({ role: 'asisten', text: 'Browser ini tidak mendukung input suara.' })
    return
  }
  speechRec = new SR()
  speechRec.lang = 'id-ID'
  speechRec.interimResults = false
  speechRec.maxAlternatives = 1
  isRecording.value = true
  speechRec.onresult = (e) => {
    const transcript = e.results?.[0]?.[0]?.transcript || ''
    isRecording.value = false
    if (transcript) kirimPesan(transcript)
  }
  speechRec.onerror = () => {
    isRecording.value = false
    pushMessage({ role: 'asisten', text: 'Tidak dapat menangkap suara. Coba lagi atau ketik pesan.' })
  }
  speechRec.onend = () => {
    isRecording.value = false
  }
  speechRec.start()
}

const toggleRekam = async () => {
  if (isRecording.value) {
    if (mediaRecorder && mediaRecorder.state !== 'inactive') {
      mediaRecorder.stop()
    }
    if (speechRec) {
      try { speechRec.stop() } catch {}
    }
    isRecording.value = false
    return
  }

  if (voiceMode.value === 'webspeech' || typeof MediaRecorder === 'undefined' || !navigator.mediaDevices?.getUserMedia) {
    mulaiWebSpeech()
    return
  }

  try {
    const stream = await navigator.mediaDevices.getUserMedia({ audio: true })
    const preferred = ['audio/webm;codecs=opus', 'audio/webm', 'audio/ogg;codecs=opus', 'audio/mp4']
    const mime = preferred.find((m) => MediaRecorder.isTypeSupported(m)) || ''
    audioChunks = []
    mediaRecorder = mime ? new MediaRecorder(stream, { mimeType: mime }) : new MediaRecorder(stream)
    mediaRecorder.ondataavailable = (e) => {
      if (e.data && e.data.size > 0) audioChunks.push(e.data)
    }
    mediaRecorder.onstop = () => {
      stream.getTracks().forEach((t) => t.stop())
      const finalMime = mediaRecorder.mimeType || mime || 'audio/webm'
      const blob = new Blob(audioChunks, { type: finalMime })
      if (blob.size > 0) kirimAudioBlob(blob, finalMime)
    }
    mediaRecorder.start()
    isRecording.value = true
  } catch {
    mulaiWebSpeech()
  }
}

watch(() => route.path, () => {
  checkStatus()
})

onMounted(() => {
  void getPermissions()
  checkStatus()
})

onUnmounted(() => {
  if (mediaRecorder && mediaRecorder.state !== 'inactive') {
    try { mediaRecorder.stop() } catch {}
  }
  if (speechRec) {
    try { speechRec.stop() } catch {}
  }
})
</script>

<template>
  <div v-if="isAktif" class="print:hidden">
    <!-- Panel Chat Melayang -->
    <div
      v-if="isOpen"
      data-testid="asisten-panel"
      class="fixed bottom-22 right-5 z-45 w-[min(380px,calc(100vw-2rem))] max-h-[70vh] bg-white rounded-2xl shadow-2xl border border-slate-200 flex flex-col overflow-hidden"
    >
      <!-- Header -->
      <div class="bg-slate-900 text-white px-4 py-3 flex items-center justify-between shrink-0">
        <div class="flex items-center gap-2.5">
          <div class="w-8 h-8 rounded-full bg-blue-600 flex items-center justify-center shrink-0">
            <Headset :size="18" />
          </div>
          <div>
            <p class="text-sm font-bold leading-tight">Asisten Tiara</p>
            <p class="text-[10px] text-slate-400">Chat &amp; Suara</p>
          </div>
        </div>
        <div class="flex items-center gap-1">
          <button
            @click="hubungkanTelegram"
            :disabled="isLoading"
            title="Hubungkan Telegram"
            class="flex items-center gap-1 text-[11px] font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 px-2.5 py-1.5 rounded-lg transition-colors cursor-pointer"
          >
            <LinkIcon :size="13" />
            <span>Telegram</span>
          </button>
          <button
            @click="isOpen = false"
            title="Tutup"
            data-testid="asisten-close"
            class="p-1.5 text-slate-400 hover:text-white hover:bg-slate-800 rounded-lg transition-colors cursor-pointer"
          >
            <X :size="18" />
          </button>
        </div>
      </div>

      <!-- Daftar Pesan -->
      <div ref="chatBodyRef" class="flex-1 overflow-y-auto p-3.5 space-y-3 bg-slate-50 min-h-48">
        <div
          v-for="msg in messages"
          :key="msg.id"
          class="flex flex-col"
          :class="msg.role === 'user' ? 'items-end' : 'items-start'"
        >
          <div
            class="max-w-[88%] rounded-2xl px-3.5 py-2.5 text-xs leading-relaxed whitespace-pre-wrap wrap-break-word shadow-xs"
            :class="msg.role === 'user' ? 'bg-blue-600 text-white rounded-br-sm' : 'bg-white text-slate-800 border border-slate-200 rounded-bl-sm'"
          >
            {{ msg.text }}

            <!-- Tombol Unduh Excel -->
            <div v-if="msg.fileBase64" class="mt-2.5">
              <button
                @click="unduhFile(msg)"
                class="inline-flex items-center gap-1.5 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-3 py-1.5 rounded-lg transition-colors cursor-pointer"
              >
                <Download :size="14" />
                <span>Unduh {{ msg.fileName || 'Excel' }}</span>
              </button>
            </div>

            <!-- Tombol Cepat (Tanggal / Pilihan D4a / Ambigu) -->
            <div v-if="msg.tombol && msg.tombol.length > 0" class="mt-2.5 flex flex-wrap gap-1.5">
              <button
                v-for="(btn, bIdx) in msg.tombol"
                :key="bIdx"
                @click="pilihTombolCepat(msg, btn)"
                :disabled="isLoading"
                class="bg-slate-100 hover:bg-blue-50 text-slate-800 hover:text-blue-700 border border-slate-300 hover:border-blue-300 text-[11px] font-semibold px-2.5 py-1 rounded-lg transition-colors cursor-pointer"
              >
                {{ btn.label }}
              </button>
            </div>

            <!-- Tombol Konfirmasi Simpan / Batal -->
            <div v-if="msg.pendingId && !msg.pendingDone" class="mt-2.5 flex items-center gap-2">
              <button
                @click="konfirmasiPending(msg, 'simpan')"
                :disabled="isLoading"
                class="inline-flex items-center gap-1 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-3 py-1.5 rounded-lg transition-colors cursor-pointer"
              >
                <Check :size="14" />
                <span>Simpan</span>
              </button>
              <button
                @click="konfirmasiPending(msg, 'batal')"
                :disabled="isLoading"
                class="inline-flex items-center gap-1 bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-xs font-bold px-3 py-1.5 rounded-lg transition-colors cursor-pointer"
              >
                <X :size="14" />
                <span>Batal</span>
              </button>
            </div>
          </div>
        </div>

        <div v-if="isLoading" class="flex items-start">
          <div class="bg-white border border-slate-200 text-slate-500 text-xs px-3.5 py-2 rounded-2xl rounded-bl-sm italic">
            Memproses...
          </div>
        </div>
      </div>

      <!-- Input Bar -->
      <form @submit.prevent="kirimPesan()" class="p-2.5 bg-white border-t border-slate-200 flex items-center gap-2 shrink-0">
        <button
          type="button"
          @click="toggleRekam"
          :disabled="isLoading"
          :title="isRecording ? 'Berhenti merekam' : 'Rekam suara'"
          class="w-9 h-9 rounded-xl flex items-center justify-center shrink-0 transition-colors cursor-pointer"
          :class="isRecording ? 'bg-rose-600 text-white animate-pulse' : 'bg-slate-100 hover:bg-slate-200 text-slate-700'"
        >
          <Square v-if="isRecording" :size="16" />
          <Mic v-else :size="18" />
        </button>
        <input
          v-model="inputText"
          type="text"
          data-testid="asisten-input"
          :disabled="isLoading"
          placeholder="Tanya data atau catat transaksi..."
          class="flex-1 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs text-slate-800 outline-none focus:ring-2 focus:ring-blue-500"
        />
        <button
          type="submit"
          data-testid="asisten-send"
          :disabled="isLoading || !inputText.trim()"
          title="Kirim"
          class="w-9 h-9 rounded-xl bg-blue-600 hover:bg-blue-700 disabled:bg-slate-300 text-white flex items-center justify-center shrink-0 transition-colors cursor-pointer"
        >
          <Send :size="16" />
        </button>
      </form>
    </div>

    <!-- Tombol Melayang Pojok Kanan Bawah -->
    <button
      @click="isOpen = !isOpen"
      data-testid="asisten-fab"
      title="Asisten Tiara"
      class="fixed bottom-5 right-5 z-45 w-14 h-14 rounded-full bg-slate-900 hover:bg-blue-600 text-white shadow-xl flex items-center justify-center transition-all hover:scale-105 active:scale-95 cursor-pointer print:hidden"
    >
      <X v-if="isOpen" :size="24" />
      <Headset v-else :size="24" />
    </button>
  </div>
</template>
