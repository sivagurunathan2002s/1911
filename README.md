# Amuthan Cattle Feeds — Enterprise Dashboard

A Next.js + Postgres (Neon) point-of-sale, warehouse, vendor tracking, analytics, and CRM dashboard for a cattle feed business.

## Project structure

```
.
├── lib/
│   ├── db.js                      # Neon Postgres client + table auto-creation
│   └── logo.js                    # Amuthan Cattle Field logo, embedded as a base64 data URI
├── pages/
│   ├── index.js                   # Main dashboard UI (Billing / Warehouse / Vendor Analytics / Analytics / CRM)
│   └── api/
│       ├── products.js            # GET list / POST create product (requires vendor name)
│       ├── products/[id].js       # PATCH restock (requires vendor name) / DELETE product
│       ├── vendors.js             # GET distinct vendor names, used for autofill
│       ├── vendor-analytics.js    # GET incoming-goods log + per-vendor summary
│       ├── checkout.js            # POST — creates an order (no SMS)
│       ├── order/[id].js          # GET single order detail (for single-order invoices)
│       ├── crm-monthly-items.js   # GET itemized rows for one customer + month (combined PDF)
│       ├── analytics.js           # GET sales report (all-time or single day)
│       ├── crm.js                 # GET order history for a phone number
│       ├── crm-monthly.js         # GET month-by-month spend breakdown
│       ├── customer-lookup.js     # GET — auto-fill customer name from phone
│       └── send-sms.js            # Standalone SMS sender (not called automatically anymore)
├── public/
│   ├── images/
│   │   └── logo.png               # Amuthan Cattle Field logo, used in navbar & footer
│   └── videos/
│       └── cow-background.mp4     # Background video used on the dashboard
├── next.config.js
├── package.json
└── .env.example
```

## What's new in this version

- **Vendor tracking**: Adding a feed brand or restocking now requires a **Vendor Name**. Previously-used vendor names autofill via a dropdown/datalist as you type.
- **Vendor Analytics tab**: a dedicated tab showing incoming-goods deliveries (vendor, product, quantity, date/time) plus per-vendor summary cards, filterable by vendor and by day.
- **Combined monthly PDF**: in Customer CRM → Monthly Report, each month now has a **📄 PDF** button that merges *every* order that customer placed that month into a single downloadable/printable PDF statement (instead of one PDF per order).
- **SMS removed from Billing**: checkout no longer sends an SMS or shows SMS messaging in the UI. The `send-sms.js` endpoint still exists standalone if you want to wire it up elsewhere.
- **Logo replaced everywhere**: the "Amuthan Cattle Field" logo you provided now appears in the navbar, the footer, and as the **favicon**.
- **Watermark on every PDF**: both the single-order invoice and the new combined monthly statement print the logo centered on the page at 30% opacity as a watermark.
- **Background gradient circles removed**: the floating blurred color orbs behind the video background were removed per request; the video + gradient overlay remain.

## Setup

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure your database**
   Copy `.env.example` to `.env.local` and set `DATABASE_URL` to a Postgres/Neon connection string:
   ```bash
   cp .env.example .env.local
   ```
   Tables (including the new `vendor_incoming` table and the `vendor_name` column on `products`) are created/migrated automatically on first request to `/api/products` (see `initDB()` in `lib/db.js`). If you already have a live database from an earlier version, the `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` statement will safely add the new column without touching existing data.

3. **Run locally**
   ```bash
   npm run dev
   ```
   Visit http://localhost:3000

4. **Deploy**
   Works out of the box on Vercel — just add `DATABASE_URL` as an Environment Variable in your Vercel project settings.

## Notes on the UI

- The background video sits at 40% opacity behind a colorful teal/blue/purple-tinted overlay (no flat black/gray panels, no floating orbs).
- Cards tilt toward your cursor, buttons burst with sparkles on click.
- To swap the background video, replace `public/videos/cow-background.mp4` and keep the same filename, or update the `<source src="...">` path in `pages/index.js`.
- To swap the logo, replace `public/images/logo.png` and regenerate `lib/logo.js`'s base64 string (used for the PDF watermark) from the new file.
