# M R X — Master Realist Expert

M R X uchun Next.js + TypeScript frontend va Express + TypeScript API dan tashkil topgan to‘liq platforma. API arizalarni PostgreSQL’da saqlaydi, ixtiyoriy ravishda Telegram bot orqali xabar yuboradi va Redis bilan ochiq katalog hamda ko‘rsatkichlarni qisqa muddat keshlaydi.

## Tuzilma

```text
mrx-platform/
├── frontend/                 # Next.js App Router, Tailwind CSS, Lucide
├── backend/                  # Express API, Drizzle ORM, SQL migratsiyalar
├── bot/                      # Python 3.11+ va aiogram v3 Telegram boti
├── deploy/nginx.conf.example
├── docker-compose.yml
└── .env.example
```

## Mahalliy ishga tushirish

Talablar: Node.js 22+, npm, Python 3.11+ (alohida ishga tushirish uchun), Docker Desktop va Docker Compose.

1. `mrx-platform` papkasida `.env.example` faylidan `.env` nusxa oling.
2. `POSTGRES_PASSWORD` uchun kamida 32 belgili harf-raqamli parol, `ADMIN_TOKEN` va `BOT_API_TOKEN` uchun esa alohida kuchli maxfiy qiymatlar belgilang. `BOT_TOKEN` ni BotFather’dan, `OWNER_CHAT_ID` ni esa bot xabar yuborishi kerak bo‘lgan shaxsiy Telegram akkauntining raqamli chat ID’sini kiriting. Bot va backend sozlamalaridagi `ADMIN_TOKEN` hamda `BOT_API_TOKEN` bir xil bo‘lishi shart. `DATABASE_URL` ni bo‘sh qoldirsangiz, Compose uni PostgreSQL sozlamalaridan tuzadi.
3. Quyidagilarni bajaring:

```sh
docker compose up --build
```

Sayt `http://localhost:3000`, API esa `http://localhost:4000/api/v1` manzillarida ishlaydi. Bot standart holatda Telegram bilan polling orqali bog‘lanadi. Birinchi ishga tushishda ma’lumotlar bazasi migratsiya qilinadi, namuna loyihalar va bepul sinov vositalari qo‘shiladi. To‘xtatish uchun `docker compose down`; ma’lumotlarni ham o‘chirish uchun `docker compose down -v` buyrug‘idan foydalaning.

### Xizmatlarni alohida ishga tushirish

PostgreSQL va ixtiyoriy Redis’ni ishga tushirgach, `backend/.env.example` faylidan `.env` nusxa oling; `DATABASE_URL`, `REDIS_URL`, `ADMIN_TOKEN`, `BOT_API_TOKEN`, `CORS_ORIGINS`, `TELEGRAM_BOT_TOKEN` va `TELEGRAM_CHAT_ID` qiymatlarini moslang. `TELEGRAM_BOT_TOKEN` va `TELEGRAM_CHAT_ID` sayt orqali kelgan arizalar haqida egasiga xabar yuborish uchun kerak. Frontend uchun ham `frontend/.env.example` faylidan `.env.local` nusxa oling. Bog‘liqliklarni backend va frontend papkalarida alohida o‘rnating:

```sh
cd backend
npm install
npm run db:migrate:dev
npm run db:seed:dev
npm run dev
```

Boshqa terminalda:

```sh
cd frontend
npm install
npm run dev
```

`frontend` server tomonda `API_INTERNAL_URL` (`http://localhost:4000/api/v1`), brauzerda esa `NEXT_PUBLIC_API_URL` manzilidan foydalanadi.

Botni alohida ishga tushirish uchun `bot/.env.example` faylidan `bot/.env` nusxa oling. `BOT_API_BASE_URL` ni `http://localhost:4000/api/v1` qiling va `BOT_TOKEN`, `OWNER_CHAT_ID`, `BOT_API_TOKEN`, `ADMIN_TOKEN` qiymatlarini kiriting. Keyin:

```sh
cd bot
python -m venv .venv
python -m pip install -r requirements.txt
python -m src.main
```

Bot loyihaga buyurtma berishda loyiha turi, budjet/muddat, tavsif va aloqa raqamini so‘raydi. Foydalanuvchi Telegram’ning telefon ulashish tugmasini bosishi yoki telefon raqami / `@username` ni yozishi mumkin. Yuborishdan oldin foydalanuvchi raqamni o‘zi taqdim etadi; ariza PostgreSQL’ga saqlanadi va egaga telefon, loyiha tafsilotlari hamda murojaatchining Telegram ID’si bilan birga yuboriladi. Savollar ham saqlanib, egaga yo‘naltiriladi. Botdan yuborilgan arizalar backend tomonidan ikkinchi marta xabarnoma qilinmaydi. Saytdan kelgan arizalar esa backend xabarnomasi orqali yuboriladi.

## Muhit sozlamalari

| Sozlama | Vazifasi |
|---|---|
| `DATABASE_URL` | PostgreSQL ulanish manzili |
| `REDIS_URL` | Qo‘shimcha Redis keshi; bo‘sh bo‘lsa kesh o‘chiriladi |
| `ADMIN_TOKEN` | `/api/v1/admin/*` yo‘llarini himoyalovchi Bearer kalit |
| `BOT_API_TOKEN` | Telegram bot va API o‘rtasidagi ichki so‘rovlarni tasdiqlash kaliti |
| `BOT_TOKEN` | BotFather bergan Telegram bot kaliti |
| `OWNER_CHAT_ID` | Buyurtma va savollar yuboriladigan egasining raqamli Telegram chat ID’si |
| `BOT_API_BASE_URL` | Bot foydalanadigan API manzili; Compose ichida `http://backend:4000/api/v1` |
| `BOT_MODE` | `polling` (standart) yoki `webhook` |
| `WEBHOOK_URL` | Webhook rejimidagi to‘liq HTTPS manzil, masalan `https://mrx.example.uz/telegram/webhook` |
| `WEBHOOK_PATH` | Webhook qabul qilish yo‘li; Nginx sozlamasi bilan mos bo‘lishi kerak |
| `WEBHOOK_SECRET` | Telegram webhook so‘rovlarini tekshiruvchi maxfiy kalit |
| `CORS_ORIGINS` | Ruxsat etilgan frontend manzillari; vergul bilan ajrating |
| `TELEGRAM_BOT_TOKEN` | Backend’dan sayt arizalariga Telegram xabarnoma yuboruvchi bot kaliti |
| `TELEGRAM_CHAT_ID` | Backend xabarnomalari yuboriladigan egasining Telegram chat ID’si |
| `ACTIVE_PARTNERS` | Ommaviy ko‘rsatkichda aks etadigan hamkorlar soni |
| `TRUST_PROXY_HOPS` | Ishonchli reverse proxy bosqichlari soni; proxysiz `0` qoldiring |
| `NEXT_PUBLIC_API_URL` | Brauzer foydalanadigan API manzili |
| `API_INTERNAL_URL` | Next.js serveri backend’ga ulanadigan ichki manzil |
| `NEXT_PUBLIC_SITE_URL` | Canonical, sitemap va Open Graph uchun asosiy domen |

Docker Compose root `.env` faylidagi qiymatlardan foydalanadi. Backend’ni Compose’siz ishga tushirish uchun `backend/.env` faylini yarating.

## API yo‘llari

Ommaviy API yo‘llari:

- `GET /api/v1/health` — API va xizmatlarning tayyorlik holati.
- `GET /api/v1/metrics` — ommaviy ko‘rsatkichlar.
- `GET /api/v1/projects?category=crm` — faol loyihalar.
- `GET /api/v1/tools` — faol bepul sinov vositalari.
- `POST /api/v1/inquiries` — Zod tekshiruvi, IP bo‘yicha so‘rov cheklovi, PostgreSQL’da saqlash va baholash; sozlangan bo‘lsa Telegram xabarnomasi ham yuboriladi.

Bot arizasi `source: "telegram_bot"` bilan keladi va `X-Bot-Token` ichki sarlavhasini talab qiladi. Bot har bir foydalanuvchidan bir daqiqada ko‘pi bilan 5 ta xabar qabul qiladi. Webhook rejimida `WEBHOOK_SECRET` Telegram’dan kelgan so‘rovlarni tekshiradi.

Boshqaruv API yo‘llari `Authorization: Bearer <ADMIN_TOKEN>` sarlavhasini talab qiladi:

- `GET /api/v1/admin/inquiries?status=new`
- `GET /api/v1/admin/inquiries/:id`
- `GET /api/v1/admin/stats` — yangi, bog‘lanilgan va yopilgan arizalar soni.
- `PATCH /api/v1/admin/inquiries/:id` — `new`, `contacted`, `closed` holatlaridan birini belgilash.
- `GET` / `POST /api/v1/admin/projects`
- `PATCH /api/v1/admin/projects/:id` — `active` holatini o‘zgartirish.

Javoblar `{ "data": ... }` yoki `{ "error": { "code", "message", "details" } }` shaklida qaytariladi. Ariza saqlangach, Telegram deep link frontend’ga yuboriladi. Bot API xabarnomasi ishlamasa ham, saqlangan ariza yo‘qolmaydi.

Bot egasi `/status` orqali arizalar va API holatini ko‘radi. Ariza kartasidagi `Qabul qilindi` tugmasi holatni o‘zgartiradi; `Javob yozish` tugmasi, kartaga Telegram’da javob berish yoki `/reply <ariza_id> <javob matni>` buyrug‘i foydalanuvchiga javob yuboradi.

## Tekshirish va yig‘ish

```sh
cd backend
npm install
npm run typecheck
npm test
npm run build

cd ../frontend
npm install
npm run typecheck
npm run build

cd ../bot
python -m unittest discover -s tests
```

Compose sozlamalarini tekshirish: `docker compose config`.

## VPS va Nginx orqali joylashtirish

1. Certbot yoki boshqa ACME vositasi bilan HTTPS’ni yoqing va domen DNS yozuvini VPS manziliga yo‘naltiring.
2. `deploy/nginx.conf.example` faylini Nginx sozlamalariga moslang: `server_name`, TLS sozlamalari va Compose tarmog‘idagi xizmat nomlarini o‘zgartiring.
3. `BOT_MODE=webhook`, `WEBHOOK_URL=https://mrx.example.uz/telegram/webhook`, `WEBHOOK_PATH=/telegram/webhook` va tasodifiy `WEBHOOK_SECRET` qiymatlarini belgilang.
4. `NEXT_PUBLIC_SITE_URL` va `NEXT_PUBLIC_API_URL` qiymatlarini HTTPS domeniga moslab, tasvirlarni qayta yig‘ing. API shu domenda bo‘lsa, `NEXT_PUBLIC_API_URL=https://mrx.example.uz/api/v1` qilib belgilang.
5. Ishlab turgan serverda backend uchun `ports: 4000:4000` va frontend uchun `ports: 3000:3000` port xaritalarini olib tashlang. Faqat Nginx kira oladigan ichki Docker tarmog‘idan foydalaning; Nginx namunasi `/telegram/webhook` so‘rovlarini bot xizmatiga uzatadi. Proxy’dan tashqari manbalardan bevosita ulanish imkonsiz bo‘lgandagina `TRUST_PROXY_HOPS=1` deb belgilang.
6. PostgreSQL va Redis ma’lumotlarini hajmlarda saqlab, muntazam zaxira nusxa oling. `.env` hamda bot tokenlarini ommaviy repozitoriyga qo‘shmang.

API ariza yuborishni tezlik bo‘yicha cheklaydi. Nginx namunasi `/api/v1/inquiries` uchun qo‘shimcha cheklovni ko‘rsatadi; qiymatlarni kutilayotgan trafik asosida moslang.
