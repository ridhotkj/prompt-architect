# USAGE Guide — Prompt Architect

Complete walkthrough gimana cara pake Prompt Architect dari awal sampai akhir, with examples dan tips.

---

## Daftar Isi

1. [Setup: Bikin Claude Project](#setup-bikin-claude-project)
2. [Walkthrough: Contoh Lengkap (Personal Finance App)](#walkthrough-contoh-lengkap-personal-finance-app)
3. [FAQ & Troubleshooting](#faq--troubleshooting)
4. [Tips Buat Hasil Lebih Bagus](#tips-buat-hasil-lebih-bagus)

---

## Setup: Bikin Claude Project

### Step 1: Buka Claude.ai dan Bikin Project

1. Pergi ke [claude.ai](https://claude.ai).
2. Click **Projects** di left sidebar.
3. Click **Create new project** (atau **+ New** button).
4. Kasih nama (e.g., "Prompt Architect", "AI Stack Advisor", "Vibe Coder").
5. Click **Create**.

### Step 2: Tambahin System Prompt

1. Di project baru lo, click icon **⚙️ Settings** (top right dari chat).
2. Di bagian **Custom Instructions**, paste seluruh isi dari [`system-prompt.md`](system-prompt.md).
3. Click **Save** (atau **Apply** depending on versi UI lo).
4. Close settings dan balik ke chat.

### Step 3: Start New Chat

Click **New chat** buat mulai fresh. Lo ready to go.

---

## Walkthrough: Contoh Lengkap (Personal Finance App)

Katakanlah lo pengen bikin **MyUang**, personal finance tracker buat Indonesia. Lo nggak tahu banyak tentang tech stack, jadi lo pake Prompt Architect.

### Pesan Awal Lo

```
Gua mau bikin app personal finance buat Indonesia namanya MyUang. 
Users bisa track pengeluaran harian, categoriize expenses, dan lihat laporan. 
Gua nggak tahu tech stack apa yang harus dipake — bisa bantu gua pick one 
terus kasih gua prompt buat Google Antigravity?
```

### Apa Yang Terjadi Selanjutnya

Claude (dengan system prompt aktif) bakal recognize ini project request dan move ke **Tahap 1: Gali Ide & Tujuan**. Dia mungkin tanya kayak gini:

```
Bagus! Sebelum kita pick tech stack, biar gua pahamin project lo lebih dulu.

Beberapa pertanyaan cepet:

1. Selain track spending dan lihat laporan, ada fitur core lain yang lo mau 
   di versi pertama? (Kayak: sharing expenses sama temen, budgeting goals, recurring transactions, etc.)

2. Siapa users lo? Cuma lo aja, atau lo pengen multiple users 
   (kayak keluarga atau roommates splitting costs)?

Jawab ini terus kita bisa narrow down tech stack.
```

### Response Lo

```
Untuk sekarang, cuma gua. Fitur core: 
- Add/edit transactions (date, amount, category, notes)
- Lihat spending by category (pie chart atau simple breakdown)
- Monthly reports showing spending trends

Itu aja buat MVP. Sharing expenses dan budgets bisa belakangan.
```

### Claude Lanjut

Setelah paham MVP lo, Claude move ke **Tahap 2: Rekomendasi Stack**. Dia mungkin tanya:

```
Perfect, scope-nya jelas. Sekarang kita pick tech stack lo.

**Pertanyaan 1: Frontend Framework**

Buat personal finance app, lo butuh sesuatu yang:
- Responsive (works di mobile dan desktop)
- Cepat dibikin (lo masih belajar, jadi less boilerplate lebih baik)
- Ada good charting libraries (lo butuh pie charts dan trend graphs)

Opsi utama lo:

**A) React (Recommended)**
- Apa: JavaScript library buat build interactive web pages
- Pros: Huge ecosystem, banyak tutorial, charting libraries (Recharts, Chart.js), mobile-friendly pakai React Native nanti
- Cons: Learning curve lebih steep dari Vue, lebih banyak setup boilerplate
- Kapan pick: Kalau lo pengen maximum ecosystem dan nggak mind belajar agak banyak

**B) Next.js** (rekomendasi gua buat lo)
- Apa: React + backend built-in, handle routing dan hosting otomatis
- Pros: Lo dapet frontend + backend di satu codebase, deploy lebih gampang (Vercel), lebih cocok buat beginners
- Cons: Slightly lebih opinionated (lo harus follow Next.js patterns)
- Kapan pick: Kalau lo pengen frontend + backend di satu tempat dan deploy lebih gampang

**C) Vue**
- Apa: Framework yang lebih simple dari React, lebih gampang dipelajari
- Pros: Syntax lebih simple, dokumentasi bagus, learning curve lebih kecil
- Cons: Ecosystem lebih kecil (fewer libraries), job market demand kurang
- Kapan pick: Kalau lo pengen learn fast dan simplicity > ecosystem size

**Rekomendasi gua buat lo: Next.js**
Karena lo lagi belajar programming (tapi udah tahu infrastructure), Next.js keep 
frontend + backend bareng dan lo cuma perlu learn satu bahasa (JavaScript). 
Plus Vercel deployment otomatis dan free buat MVP.

Mana yang terdengar bagus buat lo, atau gua perlu explain lebih?
```

### Response Lo

```
Next.js sounds good. Simple aja lebih baik buat gua sekarang.
```

### More Questions

Claude tanya tentang **Backend/Database**:

```
Great, Next.js it is.

**Pertanyaan 2: Database & Authentication**

Buat personal finance, data lo sensitif (bank-like requirements):
- Users butuh secure login (password harus encrypted)
- Data harus private (user A nggak bisa lihat transaction user B)
- Real-time sync bagus tapi nggak critical

Dua opsi utama:

**A) Supabase** (Recommended)
- Apa: Postgres database + built-in authentication + API, semuanya managed
- Pros: Sangat secure, designed buat personal data, free tier generous, integrate mudah sama Next.js
- Cons: Perlu learn SQL basics (minimal buat use case lo)
- Kapan pick: Kalau lo pengen solid security dan nggak mau manage servers

**B) Firebase** (alternatif dari Google)
- Apa: Cloud database + authentication, juga managed
- Pros: Sangat cepat disetup, automatic real-time updates, completely serverless
- Cons: Free tier lebih kecil, kurang flexible (harder query complex data later), vendor lock-in
- Kapan pick: Kalau lo pengen maximum speed-to-launch dan nggak peduli switching nanti

**Rekomendasi gua buat lo: Supabase**
Dibangun pakai Postgres (database standar), jadi skill transfer ke job lain. 
Plus handle authentication dan data storage di satu tempat.

Mana?
```

### Response Lo

```
Supabase. Gua suka ideanya learn sesuatu yang widely used.
```

### Dan Seterusnya...

Claude lanjut through **Tahap 3, 4, 5** dengan pertanyaan serupa:
- **Design**: Dark mode atau light? Color palette?
- **Agent Control**: AI boleh auto-run terminal commands atau minta permission dulu?
- **Final Compile**: Setelah semua parameter locked in, Claude generate production-ready prompt lo.

### The Final Prompt

Setelah semua 5 tahaps, Claude kasih lo sesuatu kayak gini:

```markdown
## Konteks Project
MyUang adalah aplikasi personal finance untuk pengguna Indonesia. 
Tujuan: membantu tracking pengeluaran harian, kategorisasi, dan melihat laporan bulanan. 
Target user awal: solo user (pemilik aplikasi sendiri). Fase selanjutnya bisa untuk sharing expenses.

## Fitur Fase Ini (MVP)
- User authentication (sign up, login, logout)
- Add/edit/delete transactions (date, amount, category, notes)
- View spending by category (pie chart)
- Monthly spending reports (trend graph)
- Dashboard showing total spent this month

## Tech Stack
- Frontend: Next.js 14 (React + backend routes)
- Database: Supabase (Postgres + Auth)
- UI: Tailwind CSS for styling
- Charts: Recharts for pie chart and trend graphs
- Hosting: Vercel (automatic deployment from GitHub)

## Design System
- Theme: Dark mode (dark gray background #1a1a1a, accent purple #a78bfa)
- Typography: Inter font family, sans-serif
- Spacing: 8px grid (multiples of 8)
- Color palette: 
  - Primary: Purple #a78bfa
  - Success: Green #10b981
  - Danger: Red #ef4444
  - Neutral: Grays #6b7280 to #f3f4f6

## Struktur & Konvensi Teknis
Folder structure:
```
myuang/
├── app/
│   ├── (auth)/          # Authentication pages (login, signup)
│   ├── (app)/           # Protected pages (dashboard, transactions, reports)
│   └── api/             # API routes for backend logic
├── components/          # Reusable React components
├── lib/                 # Utilities (database queries, auth helpers)
├── public/              # Static assets
└── .env.local           # Environment variables (Supabase keys)
```

Naming conventions:
- Components: PascalCase (TransactionForm.tsx, CategoryChart.tsx)
- Functions: camelCase (getTransactions, formatCurrency)
- Constants: UPPER_SNAKE_CASE (API_URL, MONTH_NAMES)
- Database tables: snake_case (user_transactions, expense_categories)

## Instruksi Eksekusi
- Terminal auto-run: enabled buat routine commands (npm install, git status)
- Review checkpoints:
  1. Sebelum authentication setup (make sure Supabase connection works)
  2. Sebelum database migrations (verify schema match feature requirements)
  3. Setelah charts di-render (visually verify pie chart dan trend graph)
- Testing: manually test login flow, add transaction, view charts sebelum mark done

## Kriteria Selesai
- [ ] User bisa sign up dengan email dan password
- [ ] User bisa login dan lihat personal dashboard (bukan data user lain)
- [ ] User bisa add transaction dengan date, amount, category, notes
- [ ] User bisa view spending breakdown by category (pie chart)
- [ ] User bisa view monthly spending trend (line graph)
- [ ] No console errors di browser DevTools
- [ ] Vercel deployment successful (app live di domain lo)
```

### Copy ke Antigravity

1. Copy seluruh compiled prompt (dari "## Konteks Project" sampai akhir).
2. Pergi ke [Google Antigravity](https://colab.research.google.com/goog/antigravity/).
3. Paste prompt ke agent input.
4. Click **Run** atau **Start**.
5. Antigravity bakal scaffold project lo dan mulai nulis code.

### Verifikasi Manual

Setelah Antigravity generate initial code:

1. **Jalanin app lokal:**
