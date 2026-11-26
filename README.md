# Personal Software & IT Projects Portfolio — Adrián Sanguino

> **English & Spanish Technical Walkthroughs (PDFs) with Real UI Screenshots**  
> **Author:** Adrián Sanguino ([LinkedIn](https://www.linkedin.com/in/adriansg01) · `adrianguerrero9876@gmail.com`) · Carterton, Oxfordshire, UK

Welcome to my project portfolio repository. Each project below includes two visual PDF guides (**English** and **Spanish**) featuring verified architecture diagrams, technical stacks, security notes, and real interface screenshots captured directly from each application.

---

## Quick PDF Index / Índice Rápido de PDFs

| Project | Stack Summary | English PDF | Spanish PDF | Live / Showcase |
| :--- | :--- | :--- | :--- | :--- |
| **1. UK Street English (PWA)** | React 19 · TypeScript · Tailwind CSS v4 · TVMaze API · Multi-LLM | [Open English PDF](./pdfs/en/UK_Street_English_Overview_EN.pdf) | [Abrir PDF en Español](./pdfs/es/UK_Street_English_Resumen_ES.pdf) | [Live App](https://adriansg25.github.io/aprende-en/) · [Source](https://github.com/adrianSG25/aprende-en) |
| **2. Car Spotter & CarDex** | Next.js 14 · TypeScript · Supabase · Gemini/Groq/OpenRouter · UK DVLA/MOT | [Open English PDF](./pdfs/en/Car_Spotter_CarDex_Overview_EN.pdf) | [Abrir PDF en Español](./pdfs/es/Car_Spotter_CarDex_Resumen_ES.pdf) | [3D Showcase](https://adriansg25.github.io/cars-showcase/) *(Private backend)* |
| **3. Gpassword (Sovereign Vault)** | WebCrypto AES-256-GCM · PBKDF2 600k · WebAuthn PRF · RFC 6238 TOTP | [Open English PDF](./pdfs/en/Gpassword_Vault_Overview_EN.pdf) | [Abrir PDF en Español](./pdfs/es/Gpassword_Vault_Resumen_ES.pdf) | Offline-First PWA *(Synthetic audit demo)* |

---

## 1. UK Street English (PWA)
A client-side Progressive Web App built with **React 19**, **TypeScript**, and **Tailwind CSS v4** designed to bridge textbook English and everyday British communication (London pubs, Tube delays, flatshare WhatsApp chats, and recent TV series).

- **Live Episode Grounding:** Queries `api.tvmaze.com` in real time before invoking the LLM so learners practise with up-to-date episode synopses without AI hallucinations.
- **Zero-Cost Client Architecture:** Works offline (`uk-street-v20` Service Worker), routes 5 optional AI providers by API key prefix (`Groq`, `Gemini`, `OpenAI`, `xAI Grok`, `OpenRouter`), and applies a Levenshtein-tolerant evaluator plus `0/2` muscle-memory repetition.
- **PDF Walkthroughs:** [UK_Street_English_Overview_EN.pdf](./pdfs/en/UK_Street_English_Overview_EN.pdf) · [UK_Street_English_Resumen_ES.pdf](./pdfs/es/UK_Street_English_Resumen_ES.pdf)

<p align="center">
  <img src="./assets/screenshots/uk-street-english/01_levels_desktop.png" alt="UK Street English Levels Map" width="48%" />
  <img src="./assets/screenshots/uk-street-english/02_whatsapp_or_vocab.png" alt="UK Street English WhatsApp Simulator" width="48%" />
</p>

---

## 2. Car Spotter & CarDex ("Mis Coches")
A mobile-first **Next.js 14**, **TypeScript**, and **Supabase** vehicle recognition platform with multi-provider vision failover, official traffic-registry lookup, and a gamified 3D collector album.

- **Verified Registry + AI Vision:** Detects UK/ES plates (`DVLA/MOT` & `ITV`) before visual identification (`@google/genai` Gemini Vision, `Groq`, `OpenRouter`) to anchor model, engine size, BHP, and tax/MOT data.
- **Anti-Cheat & 3D Collector Album:** Forensic screen/screenshot detector, 35 sports car brand chapters (294 slots across 7 rarity tiers), and gyroscope-driven 3D holographic cards.
- **PDF Walkthroughs:** [Car_Spotter_CarDex_Overview_EN.pdf](./pdfs/en/Car_Spotter_CarDex_Overview_EN.pdf) · [Car_Spotter_CarDex_Resumen_ES.pdf](./pdfs/es/Car_Spotter_CarDex_Resumen_ES.pdf)

<p align="center">
  <img src="./assets/screenshots/car-spotter/03_cardex_album_es.png" alt="CarDex Sports Album" width="48%" />
  <img src="./assets/screenshots/car-spotter/05_showcase_3d.png" alt="Holographic 3D Card Showcase" width="48%" />
</p>

---

## 3. Gpassword — Sovereign Zero-Knowledge Vault
An offline-first credential and **RFC 6238 TOTP 2FA** manager engineered with **zero external frontend dependencies** and a strict `Content-Security-Policy` (`default-src 'self'; script-src 'self'; object-src 'none'; form-action 'none'`).

- **Authenticated Encryption & Hardware Biometrics:** Uses WebCrypto `AES-256-GCM` with `PBKDF2-SHA256` (600,000 iterations) and `AAD` header binding inside `.gvault` containers, plus `FIDO2 WebAuthn PRF` (`HKDF-SHA256`) and dual-slot `GPW` recovery codes.
- **Unified Migration & Security Verification:** Imports and deduplicates Bitwarden (`.json`/`.csv`) and Apple Passwords (`.csv`), renders user data safely via `textContent` against XSS, and syncs encrypted blobs via Netlify Functions (`tests/test_crypto.mjs` passing with 0 open findings).
- **PDF Walkthroughs:** [Gpassword_Vault_Overview_EN.pdf](./pdfs/en/Gpassword_Vault_Overview_EN.pdf) · [Gpassword_Vault_Resumen_ES.pdf](./pdfs/es/Gpassword_Vault_Resumen_ES.pdf)

<p align="center">
  <img src="./assets/screenshots/gpassword/02_credentials_workspace.png" alt="Gpassword Vault Workspace" width="48%" />
  <img src="./assets/screenshots/gpassword/04_recovery_themes.png" alt="Gpassword Recovery and Themes" width="48%" />
</p>

---

## Privacy & Security Note / Nota de Privacidad y Seguridad
All screenshots in this portfolio use isolated guest sessions or synthetic test datasets (`tests/sample_bitwarden_export.json`). Private API keys, owner photos, and backend source repositories for *Car Spotter* and *Gpassword* remain strictly private.
