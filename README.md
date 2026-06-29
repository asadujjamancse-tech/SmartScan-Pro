# DoorDash Screenshot Auto Capture System

**Offline OCR + Template Engine** — automatically extract trip data from DoorDash screenshots and populate a structured database. No internet required after initial setup.

---

## Quick Start

```bash
# 1. Clone / open the project
# 2. Run setup (installs everything)
bash scripts/setup.sh

# 3. Start the app
npm run dev          # Next.js on http://localhost:3000

# Optional: start PaddleOCR service for higher accuracy
npm run start:python   # In a second terminal
```

Open **http://localhost:3000** in your browser.

---

## Features

| Feature | Status |
|---|---|
| Drag & Drop import | ✓ |
| Clipboard paste (Ctrl+V) | ✓ |
| Browse files | ✓ |
| Batch import (100+ screenshots) | ✓ |
| Auto screen-type detection | ✓ |
| Region-of-interest OCR | ✓ |
| Auto form fill | ✓ |
| Confidence indicators | ✓ |
| SQLite local database | ✓ |
| Trip history & search | ✓ |
| Export CSV / Excel / JSON / PDF | ✓ |
| Statistics dashboard | ✓ |
| Earnings chart | ✓ |
| Dark mode | ✓ |
| 100% offline | ✓ |

---

## Supported DoorDash Screens

| Screen | Detected by | Fields extracted |
|---|---|---|
| Waiting | "Finding offers" | Time, earnings, zone, wait time |
| Current Dash | "Current dash" | Restaurant, customer, pickup time, earnings |
| Navigation | "Turn left/right" | Distance, remaining time, ETA, road |
| Delivery | "Deliver to" | Customer, address, ETA, instructions, settings |
| Delivery Completed | "Delivery complete" | Final earnings, distance, duration, time |

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 · React 18 · TypeScript · TailwindCSS |
| UI Components | Shadcn UI (Radix UI) |
| Forms | React Hook Form + Zod |
| OCR Primary | PaddleOCR (Python, optional) |
| OCR Fallback | Tesseract.js (pure JS, always available) |
| Image Processing | Sharp (server-side) · OpenCV (Python) |
| Database | SQLite via Prisma ORM |
| Charts | Recharts |
| Export | xlsx · jsPDF · papaparse |

---

## Architecture

```
Screenshot
    ↓
Image Preprocessor (Sharp / OpenCV)
    ↓
Screen Detector (keyword scoring)
    ↓
ROI Cropper (template-based regions)
    ↓
OCR Engine (PaddleOCR → Tesseract.js fallback)
    ↓
Screen-specific Parser (strategy pattern)
    ↓
Validator (confidence + business rules)
    ↓
Form Mapper (auto-populate fields)
    ↓
SQLite via Prisma
```

---

## Project Structure

```
src/
├── capture/         Image preprocessing
├── detector/        Screen type detection
├── templates/       ROI definitions per screen type
├── ocr/             OCR engine (PaddleOCR + Tesseract.js)
├── parser/          Screen-specific parsers (strategy pattern)
├── validator/       Validation rules + confidence checks
├── mapper/          Form field mapping
├── database/        Prisma repository layer
├── hooks/           React hooks (useOCR, useTrips, useBatch)
├── utils/           Formatters, file utils, export utils
├── components/      React UI components
│   ├── ui/          Base shadcn components
│   ├── layout/      Sidebar, Header, Layout
│   ├── dashboard/   Stats cards, charts
│   ├── import/      Drop zone, batch progress
│   ├── form/        Trip form, confidence indicators
│   ├── trips/       Trip card, trip list
│   ├── screenshot/  Screenshot viewer
│   └── export/      Export buttons
└── pages/           Next.js pages + API routes
    └── api/
        ├── ocr/     Process + batch endpoints
        ├── trips/   CRUD endpoints
        ├── export/  CSV, Excel, JSON, PDF
        └── stats/   Dashboard statistics

python/
├── ocr_service.py   FastAPI OCR microservice
└── preprocessor.py  OpenCV image preprocessing
```

---

## Environment Variables

```env
DATABASE_URL="file:./dev.db"
PYTHON_OCR_SERVICE_URL="http://127.0.0.1:5001"
```

---

## OCR Engines

### Tesseract.js (default, always available)
- Pure JavaScript — no Python needed
- Works immediately after `npm install`
- Good accuracy for clear screenshots

### PaddleOCR (optional, higher accuracy)
- Requires Python 3.9+
- Install: `bash scripts/setup.sh` (handles it automatically)
- Start: `npm run start:python`
- The app auto-detects which engine is available

---

## Extending for Other Providers

Each provider (DoorDash, Uber Eats, etc.) needs:

1. **Templates** in `src/templates/` — define ROIs per screen type
2. **Parsers** in `src/parser/` — extract structured data
3. **Detection keywords** — register in `ScreenDetector`

The strategy pattern means zero changes to the core engine.

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/ocr/process` | Process single screenshot |
| POST | `/api/ocr/batch` | Process multiple screenshots |
| GET | `/api/trips` | List trips (search, filter, paginate) |
| POST | `/api/trips` | Create trip |
| GET | `/api/trips/:id` | Get trip |
| PUT | `/api/trips/:id` | Update trip |
| DELETE | `/api/trips/:id` | Delete trip |
| GET | `/api/stats` | Dashboard statistics |
| POST | `/api/export/csv` | Export CSV |
| POST | `/api/export/excel` | Export Excel (.xlsx) |
| POST | `/api/export/json` | Export JSON |
| POST | `/api/export/pdf` | Export PDF |
# SmartScan-Pro
