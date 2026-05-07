# ZanaAI — Zana za AI kwa Kiswahili 🌍

**Progressive Web App (PWA) ya kwanza ya AI kwa lugha ya Kiswahili.**

---

## 📦 Muundo wa Faili

```
zanaai/
├── index.html          ← App yote (icons embedded ndani)
├── manifest.json       ← PWA manifest — install prompt
├── sw.js               ← Service Worker — offline + caching
├── offline.html        ← Ukurasa wa offline (na icon ya kweli)
├── icons/
│   ├── icon-192.png    ← ZanaAI icon (192×192) — kwa PWA
│   └── icon-512.png    ← ZanaAI icon (512×512) — kwa app stores
└── README.md           ← Mwongozo huu
```

---

## 🚀 Kutumia Netlify (Rahisi Zaidi — Bure)

1. Nenda **netlify.com** → unda akaunti bure
2. Drag-and-drop **folder nzima ya `zanaai`** kwenye Netlify
3. URL yako: `https://zanaai-xxxx.netlify.app`
4. Custom domain: Site Settings → Domain → ongeza domain yako

## 🖥️ Kutumia Hostinger VPS

```bash
# 1. Unganika na VPS yako
ssh user@your-vps-ip

# 2. Nenda kwenye public_html
cd /public_html

# 3. Pakia faili zote (kutoka local machine)
scp -r ./zanaai/* user@your-vps-ip:/public_html/

# 4. Hakikisha icons folder ipo
ls public_html/icons/
# Unapaswa kuona: icon-192.png  icon-512.png
```

## 🔑 Kuweka API Key ya Anthropic

Katika `index.html`, badilisha mstari huu (karibu na mwisho wa `<script>`):
```javascript
const BACKEND = 'https://your-backend.vercel.app';
```
Au, kwa AI ya moja kwa moja (bila backend), hakikisha `ANTHROPIC_KEY` iko salama
kwenye serverless function — **kamwe usiweke kwenye index.html**.

## 📱 Icons Zilizotumika

Matumizi ya icons za ZanaAI kwenye app hii:
- **index.html** — icons zimewekwa ndani (base64 embedded) → zinafanya kazi offline
- **manifest.json** → inatumia `icons/icon-192.png` na `icons/icon-512.png` kwa install prompt
- **offline.html** → icon imewekwa ndani (base64) → inaonekana bila intaneti
- **sw.js** → inacache icons folder kwa matumizi ya offline

## ✅ Uthibitisho wa Icons

Baada ya kupakia, angalia:
1. Browser address bar — favicon ya ZanaAI inaonekana? ✓
2. Add to Home Screen → icon ya ZanaAI inaonekana? ✓  
3. Offline mode → icon bado inaonekana kwenye offline.html? ✓
4. Home screen icon → tapping inafungua app bila browser bar? ✓

## 📞 Mawasiliano

**zanaai.africa** · contact@zanaai.africa · @ZanaAI

Version 2.0 · 2026 · Afrika Mashariki
