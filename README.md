# Pacar AI 💬

Chat app dengan AI pacar virtual yang punya **5 personality unik** (tsundere, yandere, kuudere, deredere, himedere). Dia bantu lo disiplin sama daily goals dengan caranya masing-masing — sesuai kepribadian yang lo pilih.

## Stack

- **Next.js 14** (App Router)
- **TypeScript** (strict mode)
- **Tailwind CSS** (dark theme, WhatsApp-inspired UI)
- **SQLite + Prisma 7** (database lokal)
- **Groq API** (default: Llama 4 Scout) + **OpenRouter** (opsional, dicoba duluan kalau di-set)

## Cara Jalanin Lokal

### 1. Clone & Install

```bash
cd ai-pacar-toxic
npm install
```

### 2. Dapetin API Key Groq

1. Buka [console.groq.com/keys](https://console.groq.com/keys)
2. Daftar / login (free tier cukup)
3. Klik **Create API Key**
4. Copy key-nya (dimulai dengan `gsk_...`)

> Opsional: bisa juga pakai [OpenRouter](https://openrouter.ai/) sebagai provider utama.
> Kalau `OPENROUTER_API_KEY` di-set, dia dicoba duluan dan Groq jadi fallback.

### 3. Setup Environment

```bash
cp .env.example .env
```

Edit `.env`:

```env
DATABASE_URL="file:./dev.db"
GROQ_API_KEY="gsk_xxxxxxxx"           ← paste API key lo di sini

# Opsional — OpenRouter sebagai provider utama:
# OPENROUTER_API_KEY="sk-or-xxxxxxxx"
# OPENROUTER_MODEL="deepseek/deepseek-chat:free"
```

### 4. Setup Database

```bash
npx prisma migrate dev
```

### 5. Jalanin Dev Server

```bash
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000) — lo bakal diarahkan ke halaman setup.

---

## Struktur Project

```
ai-pacar-toxic/
├── app/
│   ├── api/
│   │   ├── chat/route.ts       ← kirim pesan, panggil Claude
│   │   ├── messages/route.ts   ← ambil riwayat chat
│   │   └── user/route.ts       ← create & read user
│   ├── chat/page.tsx           ← UI chat mirip WhatsApp
│   ├── setup/page.tsx          ← halaman setup awal
│   ├── layout.tsx
│   └── page.tsx                ← redirect ke /setup atau /chat
├── components/
│   ├── ChatBubble.tsx
│   └── TypingIndicator.tsx
├── lib/
│   ├── db-helpers.ts           ← query progress & streak
│   ├── mood.ts                 ← logika mood harian AI
│   ├── prisma.ts               ← singleton Prisma client
│   ├── prompts.ts              ← builder system prompt Claude
│   └── types.ts                ← TypeScript types
├── prisma/
│   └── schema.prisma           ← schema database
└── .env.example
```

## Fitur Phase 1 (Done)

- [x] Halaman `/setup` — input nama, nama AI, gender, toxic level, goals
- [x] Halaman `/chat` — UI mirip WhatsApp (dark mode, bubble, typing indicator, auto-scroll)
- [x] `/api/user` — create & read user
- [x] `/api/chat` — kirim pesan, load konteks, panggil Claude, simpan ke DB
- [x] `/api/messages` — load riwayat chat
- [x] Mood system — 4 mood harian (manja/ngambek/sarkas/sweet), deterministic per hari
- [x] Progress tracking — hitung streak & completion rate 7 hari terakhir
- [x] System prompt solid dengan personality rules, contoh, dan hard rules safety

## Fitur Phase 2 (Coming Soon)

- [ ] `/api/extract` — auto-detect goals dari chat (structured output)
- [ ] Halaman `/dashboard` — streak chart, progress 7 hari (Recharts)
- [ ] Auto-detect input progress ("tadi gym 1 jam" → update goal)
- [ ] Multi-user support + auth

## Catatan Penting

- **Single user**: userId disimpan di `localStorage`. Untuk reset, klik ⚙️ di header chat.
- **SQLite**: database file ada di `dev.db` (root project). Hapus file ini untuk reset semua data.
- **API Cost**: gratis — pakai free tier Groq (default `meta-llama/llama-4-scout-17b-16e-instruct`) atau model `:free` dari OpenRouter. Model bisa diganti via env `GROQ_MODEL` / `OPENROUTER_MODEL`.
