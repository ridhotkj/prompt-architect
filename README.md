# Prompt Architect

**Workflow bertenaga AI untuk generate prompt yang aware dengan tech stack, khusus untuk vibe coding di Google Antigravity (dan lebih dari itu).**

Berhenti nebak-nebak tech stack dan menulis prompt yang samar-samar. Prompt Architect adalah system prompt Claude yang interogasi kebutuhan project lo, rekomendasikan tools yang tepat dengan trade-off dijelaskan, terus compile jadi satu prompt siap pakai buat AI coding agent lo.

## Apa Itu Ini

Structured system prompt + workflow untuk Claude yang bisa:
- **Interogasi ide lo** — tanya pertanyaan yang tepat biar lo bener-bener mikir through project lo, bukan asal-asalan.
- **Rekomendasikan tech stack dengan cerdas** — suggest frontend/backend/database/hosting options dengan pros, cons, dan learning curve (bukan cuma "pick one aja").
- **Jelaskan trade-off pake bahasa biasa** — berguna banget kalau lo masih pemula programming (kayak penulisnya, yang background dari networking/infrastructure).
- **Compile prompt final** — generate production-ready prompt yang bisa langsung di-copy-paste ke Google Antigravity (atau Codeium, atau AI coding agent lainnya).
- **Scale dari MVP sampai full features** — bantu lo break down project besar jadi fase-fase biar nggak overwhelm AI agent (dan diri lo sendiri).

## Apa Ini BUKAN

- **Bukan code generator sendiri** — tool ini generate *prompt*, bukan kode. Koding sebenarnya terjadi di Antigravity atau AI editor pilihan lo.
- **Bukan silver bullet** — prompt bagus pun nggak jamin kode sempurna. Lo tetap perlu test, verifikasi, dan iterate manual.
- **Nggak opinionated tentang satu stack** — rekomendasinya based on kebutuhan lo spesifik, bukan dogma.

## Kenapa Lo Perlu Ini

### Masalahnya
Waktu lo belajar coding (terutama kalau background dari infrastructure/ops), lo bakal stuck di:
- "Apa bedanya React sama Vue? Mana yang harus gua pick?"
- "Gua perlu FastAPI atau bisa pake Next.js serverless functions aja?"
- "Firebase atau Supabase? Apa sih bedanya yang berpengaruh ke app gua?"
- Akhirnya lo either nebak-nebak, atau nulis prompt yang samar-samar dan dapat kode yang samar-samar juga.

### Solusinya
Prompt Architect automasi conversation tentang decision-making. Dia tanya *kenapa* lo perlu setiap piece dari stack, jelaskan trade-off yang lo beneran lakukan, dan kasih enough context biar lo bisa pilih dengan informed.

Terus dia ambil semua itu dan compile jadi satu prompt yang clear dan structured yang bisa AI agent lo execute dengan sempurna — no fluff, no missing context.

## Quick Start

### Prerequisites
- Punya akun Claude.ai subscription (Claude 3.5 Sonnet atau lebih baru recommended).
- Akses ke Google Antigravity (atau AI coding agent lain yang terima detailed prompts).

### 1. Bikin Claude Project
1. Pergi ke [claude.ai](https://claude.ai) → **Projects** → **Create new project**.
2. Kasih nama kayak "Prompt Architect" atau "AI Stack Advisor".
3. Di bagian **Custom Instructions**, paste isi dari [`system-prompt.md`](system-prompt.md).
4. Save dan start new chat.

### 2. Jelaskan Project Lo
Mulai dengan sesuatu yang simple:
```
Gua mau bikin app personal finance buat Indonesia. Users bisa track pengeluaran harian 
dan lihat laporan. Gua nggak tahu tech stack apa yang harus dipake — 
bisa bantu gua pick terus generate prompt buat Antigravity?
```

### 3. Jawab Pertanyaan
Claude bakal tanya clarifying questions tentang:
- App lo sebenarnya ngapain.
- Siapa yang pake dan kenapa.
- Fitur mana yang MVP vs nice-to-have.
- Preferensi desain.
- Seberapa hands-on lo pengen sama AI agent.

Jawab jujur. Ini step paling penting — **output yang bagus tergantung input yang bagus**.

### 4. Dapatin Compiled Prompt Lo
Claude bakal generate final prompt yang terstruktur kayak gini:
```
## Konteks Project
[tujuan app lo dan target users]

## Fitur Fase Ini
[scoped feature list buat fase ini aja]

## Tech Stack
[frontend, backend, database, hosting — stack pilihan lo]

## Design System
[warna, typography, mood]

## Struktur & Konvensi Teknis
[folder structure, naming conventions]

## Instruksi Eksekusi
[automation level, review checkpoints]

## Kriteria Selesai
[gimana lo tahu fase ini berhasil]
```

### 5. Copy ke Antigravity
Copy seluruh compiled prompt dan paste ke Google Antigravity (atau AI coding agent lo). Hit start.

### 6. Verifikasi Manual
Setelah Antigravity generate kode:
- Jalanin app lokal.
- Test core flow end-to-end.
- Cek browser console buat error.
- Kalau ada yang salah, kasih feedback spesifik ke Antigravity (bukan cuma "fix it" — bilang *apa* yang break dan gimana cara reproduce-nya).

## Contoh

Cek folder [`EXAMPLES/`](EXAMPLES/) buat real-world compiled prompts:
- [`myuang-mvp-prompt.md`](EXAMPLES/myuang-mvp-prompt.md) — Personal finance app (React + FastAPI + Supabase).
- [`simple-todo-app-prompt.md`](EXAMPLES/simple-todo-app-prompt.md) — Bare-bones Todo app (Next.js + Firebase).

Ini nunjukin gimana *output* dari Prompt Architect kayak apa, jadi lo tahu what to expect.

## Gimana Cara Kerjanya (The Workflow)

Prompt Architect follow 5-stage interview → compile flow:

1. **Tahap 1 — Gali Ide & Tujuan**
   - Apa app-nya? Siapa yang pake? Kenapa?
   - Fitur mana yang MVP?

2. **Tahap 2 — Rekomendasi Stack**
   - Frontend: React? Vue? Next.js?
   - Backend: Node.js? FastAPI? Serverless?
   - Database: Supabase? Firebase? Custom Postgres?
   - Hosting: Vercel? Firebase Hosting? Yang lain?
   
   Setiap rekomendasi include pros/cons/kapan-harus-dipakai.

3. **Tahap 3 — Desain & Konvensi**
   - Preferensi visual (dark mode, warna, vibe).
   - Naming conventions, folder structure, component patterns.

4. **Tahap 4 — Parameter Kontrol Agent**
   - AI boleh auto-run command rutin atau minta approval dulu?
   - Review checkpoint lo mau di mana?

5. **Tahap 5 — Compile Prompt Final**
   - Ambil semua di atas dan generate satu structured prompt yang ready buat Antigravity.

Liat [`USAGE.md`](USAGE.md) buat detailed walkthrough dengan contoh.

## Siapa Ini Buat

- **Developer self-taught** yang lagi belajar code dan nggak tahu satu stack dari yang lain.
- **Infrastructure/ops folks** (kayak penulisnya) yang lagi transisi ke full-stack development.
- **Freelancer / solopreneur** yang build project solo dan pengen struktur tanpa proses overhead.
- **Siapa aja yang pake vibe coding** sama Antigravity, Codeium, atau Claude Code dan bosen nulis prompt yang mediocre.

## Bahasa

Tool ini primarily dalam **Bahasa Indonesia** (karena penulisnya orang Indonesia dan tool ini lahir dari Indonesian project work). Tapi framework-nya universal — feel free translate system prompt ke bahasa lo dan adapt sesuai kebutuhan.

## Kontribusi

Ketemu gap di prompting workflow? Punya contoh yang mau di-share? Issues dan pull requests welcome.

Please include:
- Apa yang lo ubah dan kenapa.
- Contoh prompt yang benefit dari perubahan.

## Lisensi

MIT. Pake sesuka lo — commercially, educationally, modify, fork, whatever.

## Dibuat Oleh

**Ridho Irwansyah** — SMK jurusan networking yang lagi belajar full-stack development through vibe coding dan kompetisi.

- GitHub: [@ridhoirwansyah](https://github.com/ridhoirwansyah)
- Portfolio/Blog: [ridhoirwansyah.my.id](https://ridhoirwansyah.my.id)
- Do Service (freelance IT): [@doservice.id](https://instagram.com/doservice.id)

---

**Langkah berikutnya?** Cek [`USAGE.md`](USAGE.md) buat detailed walkthrough, atau langsung ke bikin Claude Project dan paste [`system-prompt.md`](system-prompt.md).
