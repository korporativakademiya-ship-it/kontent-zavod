# Kontent Fabrika (kontent-zavod)

> **Arxivlangan — 2026-11-27.** Loyiha to'xtatilgan, kod shu yerda to'liq saqlanadi. Repo faqat o'qish uchun.
> Qayta ishga tushirish kerak bo'lsa: GitHub → Settings → «Unarchive this repository», keyin pastdagi «Qayta ishga tushirish» bo'limi.

Telegram kanal uchun kontentni AI agentlar jamoasi tayyorlaydi va kanalga o'zi chiqaradi:

```
g'oya topish → haftalik reja → matn / karusel / maqola / video → rahbar tasdig'i (yoki avto rejim) → kanal
```

Rahbar hamma narsani Telegram'dagi ofis guruhida boshqaradi: g'oya beradi, qoralamani tasdiqlaydi, tahrir qiladi, vaqt belgilaydi.
Bot rahbar tuzatishlaridan uslubni o'rganib boradi.

## Tarkibi

| Papka | Nima qiladi | Texnologiya |
|---|---|---|
| [`kontent-zavod/`](kontent-zavod/) | **Miya**: agentlar, haftalik reja, avto rejim, Telegram bot, kanalga chiqarish, n8n uchun API, Kotibim CRM bilan sinxron | Node.js, grammY, node-cron, Claude (Agent SDK / API), Gemini (ovoz, rasm), Playwright + ffmpeg |
| [`kontent-render/`](kontent-render/) | **Video yig'uvchi**: JSON sahnalardan 9:16 MP4 (grid, doska, plakat, chat, ekran shablonlari, ovoz, musiqa) | Node.js HTTP server, Playwright, ffmpeg |
| [`kontent-render/n8n/`](kontent-render/n8n/) | n8n doska workflow'i (`yasa.py` → `kontent-doska.json`) | n8n |

Ma'lumotlar bazasi yo'q: holat (qoralamalar, reja, uslub xotirasi, videolar) `DATA_DIR` papkasida JSON va fayllar ko'rinishida saqlanadi.

## Agentlar (`kontent-zavod/src/agents/`)

| Agent | Vazifasi |
|---|---|
| `researcher` | g'oya izlaydi: kuzatilayotgan Telegram kanallar, Instagram profillar, internet |
| `strategist` | g'oyaga format, rubrika, CTA kodi tanlaydi |
| `planner` | 7 kunlik reja tuzadi (rubrikalar, chiqish vaqtlari) |
| `copywriter`, `article` | post va Telegram maqolasi yozadi |
| `factcheck` | raqam va da'volarni internetdan tekshiradi |
| `director`, `motion`, `kino`, `reels` | video ssenariy va sahnalar |
| `stylist` | rahbar postlari va tahrirlaridan uslub va doimiy qoidalarni chiqaradi |
| `kontent` | n8n doska uchun suhbat oqimi: g'oya → prodyuser TZ → muallif → tanqidchi |

Batafsil ish oqimi, buyruqlar va tugmalar — [`kontent-zavod/README.md`](kontent-zavod/README.md).
Video servis va n8n doska — [`kontent-render/README.md`](kontent-render/README.md).

## Qayerda ishlagan (2026-11-27 holati)

| Joy | Holat |
|---|---|
| Railway `kontent-zavod`: servislar `kontent-bot` (Root Directory `/kontent-zavod`) va `kontent-render` (`/kontent-render`, faqat ichki tarmoq) | oxirgi deploy 2026-11-09 |
| Railway `kontent-doska`: n8n + Postgres + `kontent-render` (eski nusxa, kodi `kotibim` reposida edi) | **o'chirilgan 2026-11-27**. n8n bazasining `pg_dump` zaxirasi va muhit o'zgaruvchilari olingan, egasidan so'raladi |

## Qayta ishga tushirish

Talablar: Node.js 20+, ffmpeg. Video uchun Chromium (Playwright o'rnatadi yoki Dockerfile'da bor).

```bash
# 1) miya + bot
cd kontent-zavod
cp .env.example .env        # to'ldiring: BOT_TOKEN, ADMIN_IDS, GROUP_ID, CHANNEL_ID, LLM_MODE, kalitlar
npm install && npm start

# 2) video servis (ixtiyoriy, KONTENT_RENDER_URL orqali ulanadi)
cd ../kontent-render
npm install && HOST=0.0.0.0 PORT=8080 npm start

# testlar
npm test                    # har ikki papkada
```

Railway'da: yangi loyiha → shu repo → har servis uchun Root Directory (`kontent-zavod` yoki `kontent-render`) → Variables'ga `.env`
qiymatlari → `/data` volume va `DATA_DIR=/data`. Video uchun kamida ~1 GB xotira kerak.

### Asosiy muhit o'zgaruvchilari

| Guruh | O'zgaruvchilar |
|---|---|
| Telegram | `BOT_TOKEN`, `ADMIN_IDS`, `GROUP_ID`, `CHANNEL_ID`, `APPROVAL_TOPIC_ID`, `LOG_TOPIC_ID`, `PRODUCT_TOPICS` |
| AI | `LLM_MODE` (`api` yoki `max`), `ANTHROPIC_API_KEY` / `CLAUDE_CODE_OAUTH_TOKEN`, `MODEL`, `GEMINI_API_KEY` |
| Jadval | `DAILY_CRON`, `POST_TIMES`, `PLAN_CRON`, `PLAN_DAYS`, `REPORT_CRON`, `AVTO_REJIM` |
| Ovoz va video | `TTS_PROVIDER`, `GEMINI_VOICE`, `AZURE_*`, `ELEVENLABS_*`, `KONTENT_RENDER_URL`, `HEYGEN_*` |
| Integratsiyalar | `N8N_API_KALIT`, `KOTIBIM_URL`, `KONTENT_API_KALIT`, `IG_ACCESS_TOKEN`, `IG_USER_ID`, `USLUB_KANAL` |

To'liq ro'yxat izohlari bilan: [`kontent-zavod/.env.example`](kontent-zavod/.env.example). Kalitlar repoda saqlanmaydi.
