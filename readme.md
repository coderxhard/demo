
<h1 align="center">
  <img src="https://img.shields.io/badge/Roghar-Health%20for%20Migrants-2b7cff?style=for-the-badge&logo=github" alt="Roghar Badge" />
  <br>
  <strong>Roghar</strong>
  <br>
  <sub>Portable Digital Health Records for Migrant Workers • Kerala Pilot • SDG-aligned</sub>
</h1>

<p align="center">
  <!-- Replace these GIFs with your demo GIFs in assets/ -->
  <img src="assets/demo-qr-scan.gif" alt="Live Demo: QR Scan" width="720" />
  <br/>
  <em>QR-scan demo (left) • Offline sync demo (right)</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-PoC-blue.svg" alt="status" />
  <img src="https://img.shields.io/badge/security-AES256-important.svg" alt="security" />
  <img src="https://img.shields.io/badge/SDG-3%2C10%2C17-green.svg" alt="sdg" />
  <img src="https://img.shields.io/badge/Stack-Flutter%20|%20NestJS%20|%20TensorFlow-blueviolet.svg" alt="stack" />
</p>

---

## 🔥 TL;DR
**Roghar** gives migrant workers a portable, multilingual, and secure Digital Health Record (DHR) accessible via a QR/Unique ID at any partnered hospital/clinic. Offline-first, encrypted storage, optional blockchain audit trail & AI-based risk alerts. Kerala pilot focus; scalable nationwide.

---

## 🧩 Key Features (short)
- Unique Digital Health ID + printable QR card  
- Offline-first mobile app (Flutter) with automatic sync  
- Multilingual UI (Hindi, Malayalam, Tamil, Bengali, English)  
- Secure authentication (ABHA / Aadhaar OTP fallback / unique fallback ID)  
- FHIR-compatible records for interoperability  
- AI-based predictive alerts (BP / Sugar / risk flags)  
- Tamper-proof logging (blockchain hash) — optional  
- Notifications (FCM push + SMS fallback via MSG91/Twilio)  
- Hospital & Govt dashboards (web) for analytics & resource planning

---

## 🎯 Showstoppers (what to demo)
1. Live QR scan → instant patient record on hospital portal (GIF)  
2. Offline record entry on worker app → go online → auto-sync (GIF)  
3. Language toggle (English ↔ Malayalam) and voice assist demo  
4. AI alert: "⚠️ High Risk — consult doctor" popup from vitals

---

## 🛠 Tech Stack & APIs (concise)
**Mobile:** Flutter (Android + iOS)  
**Web:** Next.js / React (Doctor & Govt dashboards)  
**Backend:** NestJS (REST + GraphQL option)  
**DB:** PostgreSQL / MongoDB (encrypted fields)  
**Storage:** AWS S3 / GCP Storage (reports/images)  
**Auth:** ABHA / Aadhaar OTP (primary), Firebase Auth (fallback)  
**Messaging:** Firebase Cloud Messaging (FCM), Twilio/MSG91 for SMS  
**Translation:** LibreTranslate / IndicTrans2 (HuggingFace)  
**AI:** TensorFlow / PyTorch (models for vitals trend detection)  
**Interoperability:** FHIR standard (HL7)  
**Blockchain:** Hyperledger / lightweight Ethereum for hashes (optional)  
**Containerization:** Docker, K8s for production

---

## 🔗 Architecture Flow (one-liner)
`Flutter App -> QR/ID -> NestJS API (Auth via ABHA) -> DB (encrypted) -> Blockchain hash -> AI inference -> Notifications (FCM/SMS) -> Hospital Portal (Next.js)`

---

## ▶️ Quick Start (developer)
> Repo structure suggestion:
/mobile # Flutter app
/backend # NestJS APIs
/ai # models & inference scripts
/dashboard # Next.js doctor/govt UI
/assets # demo GIFs, logos, screenshots
README.md

shell
Copy code

### Backend (example)
```bash
cd backend
npm install
# set env: DB_URL, ABHA_CLIENT_ID, S3 creds, JWT_SECRET, LIBRETRANSLATE_URL
npm run start:dev
Mobile (Flutter)
bash
Copy code
cd mobile
flutter pub get
flutter run
🔁 Useful Code Snippets
1) Generate QR (Node.js example using qrcode)
javascript
Copy code
// backend/src/utils/qrcode.js
const QRCode = require('qrcode');

async function genQR(text) {
  try {
    return await QRCode.toDataURL(text);
  } catch (err) {
    throw err;
  }
}

module.exports = { genQR };
2) LibreTranslate simple POST (curl)
bash
Copy code
curl -X POST "https://libretranslate.com/translate" \
  -H "Content-Type: application/json" \
  -d '{"q":"Hello, how are you?","source":"en","target":"ml","format":"text"}'
3) Python short sample using googletrans (easy demo)
python
Copy code
from googletrans import Translator
t = Translator()
print(t.translate("Get well soon", src="en", dest="hi").text)  # "जल्दी ठीक हो जाओ"
4) Sample AI inference (pseudo)
python
Copy code
# ai/infer.py (pseudo)
import tensorflow as tf
model = tf.keras.models.load_model('models/bp_predictor.h5')
def predict_risk(features):
    score = model.predict([features])[0][0]
    return "HIGH" if score > 0.7 else "NORMAL"
🔐 Security & Privacy (concise)
TLS for all transport (HTTPS)

AES-256 encryption for sensitive DB fields (PHI)

Role-based access control (Patient / Doctor / Admin / Govt)

Audit logs + optional blockchain-stored hashes for tamper-proofing

Data minimization & consent screen during registration

📈 Impact / KPIs (suggested to show to judges)
Migrants onboarded (pilot)
Avg. time saved per visit (minutes)

Duplicate tests avoided
% increase in follow-ups & vaccination reminders delivered

🧪 Pilot Plan (Kerala)
Partner with 2 hospitals + 1 large employer (construction/plantation)

Onboard 200 migrant workers (ID + QR)

Run 2-week field test: record entry, offline sync, hospital access, SMS reminders

Collect feedback, log issues, iterate

📚 References
WHO SDG docs — https://www.who.int

ABHA / NDHM docs — https://ndhm.gov.in

IndicTrans2 (AI4Bharat) — https://huggingface.co/ai4bharat/indictrans2

LibreTranslate — https://libretranslate.com

✅ How to prepare demo GIFs (short)
Record screen (OBS / QuickTime / ScreenToGif) for: QR-scan flow (6s), offline entry+sync (6s).

Convert to GIF optimized:

bash
Copy code
ffmpeg -i demo.mp4 -vf "scale=720:-1" -r 12 -f gif demo.gif
gifsicle -O3 demo.gif -o demo-optimized.gif
Put GIFs in assets/ and reference them above.

👥 Contributors / Contact
Team Hack's Hub — Email: mayank@example.com — LinkedIn: https://linkedin.com/in/mayank
(Replace contact details before submission)

<p align="center"> <em>Built with ❤ for migrant workers — portable, secure health records that travel with them.</em> </p> ```
