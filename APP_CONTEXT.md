# APP_CONTEXT — REZEN-Sites

> **Versione:** 1.1
> **Ultimo aggiornamento:** 2026-07-15 (refresh post-bootstrap — vedi §13)
> **Ruolo del file:** scheda identità completa dell'app. Una copia vive anche in VerumFlow OS (gestionale) → Documentazione → Governance/REZEN Sites, per il Runner di Produzione: se lo modifichi qui, ri-esegui `scripts/import-governance-docs.ts` nel repo del gestionale per tenerla allineata.
>
> ⚠️ **Questo repo è il pilota del Runner di Produzione** (Stanza 5 del gestionale VerumFlow OS, D-010): è il repo di default su cui l'agente automatico clona/edita/apre PR reali quando uno sprint non è collegato a un cliente specifico. Verificare sempre lo stato del branch/PR prima di assumere che una modifica qui sia "solo" lavoro umano.

---

## 1. Identità

| Campo | Valore |
|-------|--------|
| Nome | REZEN-Sites |
| Dominio business | Piattaforma di generazione siti web AI-driven con visual page builder, design system Luminous Engine, integrazione GitHub |
| Tagline | (TBD) |
| Repo GitHub | `Rezencorp25/rezen-sites` |
| Production URL | N/A (prototype) — Firebase App Hosting `rezen-sites-preview` |
| Anno di nascita | 2026 |

---

## 2. Stadio attuale

**Stadio:** `prototype`

**Motivazione**: README dichiara "DOC 1 — Prototype Build, Fase 1 Fondazioni completa". Design system Luminous Engine implementato, login + proxy auth pronti, firestore rules **aperte** (prototipo), seed mock attivo. Non ancora in playbook §8 (app più recente).

**Trigger di passaggio al prossimo stadio**: completamento delle "Fondazioni" + decisione di portare in produzione cliente → Pre-production hardening sprint.

**Aggiornamento post-bootstrap (2026-07-15)** — lo scope è cresciuto molto oltre "Fase 1 Fondazioni" (bootstrap 2026-05-15), non ancora riflesso nel dettaglio di §5/§6/§7 sotto:
- Piano v2 completo (13 sprint, S5→S15 chiusi): Rank Tracking, moduli SEO/AEO/GEO (AI Visibility/Sentiment/Citations), Onboarding wizard, Reports PDF white-label, Meta Ads + CPL, Self-Service Integrations (6 provider via Secret Manager), multi-LLM GEO tracking (Anthropic/OpenAI/Gemini, cost cap $15/cliente/mese), system-health dashboard, rate-limiting `_rate_limits`.
- Editor visivo avanzato: color/font picker, image resize, inline editing SPA via `@babel/parser` AST (oltre al Puck base già in §5).
- **Firestore rules**: verificare stato attuale prima di qualunque deploy verso un cliente reale — non risulta conferma che siano state chiuse dal bootstrap.
- Dettaglio completo: VerumFlow OS → Documentazione → "REZEN Sites".

---

## 3. Target user

- **Utenti finali** (TBD): clienti che vogliono generare/gestire siti web AI-driven
- **Dev**: credenziali demo `demo@rezen.dev / rezen2026`

---

## 4. Stack tecnologico

> ⚠️ **Stack alternativo** rispetto al default Verumflow standard: Next.js 16 invece di React + Vite. Eccezione importante documentata.

### Frontend
- **Next.js 16.2.4** (App Router) — ⚠️ **eccezione** vs default Verumflow (React 19 + Vite 6)
- React 19.2.4 + TypeScript 5
- **Tailwind 4** (`@tailwindcss/postcss`) ✅
- **shadcn 4.3.1** ✅ + `class-variance-authority` + `tailwind-merge` + `tw-animate-css` ✅
- **Sonner 2.0.7** ✅ (toast — già stack standard Verumflow!)
- Lucide React 1.8 ✅
- **zustand 5.0.12** — ⚠️ eccezione vs default Verumflow (React Context + custom hooks)
- react-hook-form 7.72 + @hookform/resolvers 5.2 + Zod 4.3 ✅
- **@anthropic-ai/sdk 0.90** (AI multi-agente integrato nell'app)
- @babel/parser/generator/traverse/types 7.29 (code AST manipulation)
- @base-ui/react 1.4.1
- @dnd-kit/core + @dnd-kit/sortable (drag & drop)
- **@measured/puck 0.20.2** (visual page builder — feature cardine)
- @monaco-editor/react 4.7 (code editor inline)
- @octokit/app + auth-app + rest (integrazione GitHub completa)
- @tanstack/react-table 8.21 + react-virtual 3.13
- @tiptap/react 3.23 + starter-kit + extension-link + pm (rich text editor)
- cheerio 1.2 (HTML parsing server-side)
- gsap 3.15 (animazioni avanzate — vs Framer Motion default)
- jspdf 4.2 + jspdf-autotable 5 (export PDF)
- jszip 3.10
- recharts 3.8
- react-colorful 5.6
- next-themes 0.4.6 (theme switching)
- date-fns 4.1 ✅
- @google-cloud/secret-manager 6.1, google-auth-library 10.6

### Backend / Cloud
- Firebase Functions (Node 22), `firebase-functions ^7.2.5`
- firebase-admin ^13.8
- @google-cloud/secret-manager
- @react-pdf/renderer 4.5 (PDF generation server-side)
- **Firebase project**: `rezen-sites-preview`
- **Firebase App Hosting** (NON hosting classico — `apphosting.yaml`, backendId `rezen-sites-preview`)
- Firestore + Storage + Functions + Emulator Suite completa (auth/firestore/hosting/functions/UI)

### Test
- **Playwright 1.59** ✅
- **Vitest 4.1** + @vitest/ui ✅
- @testing-library/react 16.3 + @testing-library/jest-dom 6.9 ✅
- firebase-tools 15.15
- tsx 4.21

### Dev tooling
- Package manager: **npm** (`package-lock.json`) — *raccomandato pnpm da stack Verumflow, ma allineato a shadcn install command*
- ESLint configurato
- PostCSS

### Eccezioni rispetto allo stack standard Verumflow

| Eccezione | Motivazione |
|-----------|-------------|
| **Next.js 16** (App Router) vs React + Vite | Scelta per SSR + SEO necessari su prodotto sites-generation. ADR formale da scrivere. |
| **zustand** vs React Context + custom hooks | Più scalabile per app complessa (visual builder + AI agents). ADR opzionale. |
| **GSAP** vs Framer Motion | Animazioni avanzate per design system Luminous Engine. |
| **Firebase App Hosting** vs Firebase Hosting classico | Necessario per SSR Next.js. |
| **npm** vs pnpm | Default install di shadcn comando funziona con entrambi. Considerare passaggio a pnpm. |
| **Rules Firestore aperte (prototipo)** | Documentato, da chiudere al passaggio a hardening sprint. ⚠️ **MAI andare in produzione senza chiudere le rules.** |

### Pattern Verumflow GIÀ presenti ✅ (REZEN è la più allineata al nuovo stack 2026)

- Tailwind 4 ✅
- shadcn/ui ✅
- Sonner ✅
- react-hook-form + Zod ✅
- Vitest + RTL + Playwright ✅
- Lucide React ✅
- date-fns ✅

---

## 5. Architettura specifica (perle da preservare)

1. **Next.js 16 App Router**: `app/` con segmenti `(app)`, `(auth)`, `api`, `preview`, `sites`. ⚠️ **Next 16 ha breaking changes** (regola critica già documentata nel vecchio `AGENTS.md` — vedi sotto)
2. **`proxy.ts` (era middleware)**: Next.js 16 ha rinominato middleware → proxy
3. **Visual Page Builder via `@measured/puck`**: feature cardine, gestione layout drag&drop persistito in Firestore
4. **Code AST manipulation** (`@babel/parser/generator/traverse/types`): per generazione codice automatica AI-driven
5. **Integrazione GitHub completa via Octokit** (auth-app + rest): per push/pull di codice ai repo cliente
6. **Anthropic SDK integrato** (`@anthropic-ai/sdk 0.90`): per workflow AI multi-agente all'interno dell'app stessa
7. **Design system "Luminous Engine"**: Tailwind 4 tokens + Inter + gradient custom — single source di brand REZEN

---

## 6. Sezioni standard Verumflow presenti

| Componente | Presente | Note |
|------------|----------|------|
| Modulo Feedback | ❌ no | Da implementare se app va in produzione |
| Co-creation Hub | ❌ no | Non applicabile in questa fase |
| Privacy Rights section | ❌ no | Da implementare in hardening sprint (auth presente ma rules aperte) |
| Consent Banner cookie | ❌ no | Da implementare in hardening sprint |
| Compliance baseline kit | ❌ no | Da implementare in hardening sprint |
| Auth | `auth-prototype` (login + proxy auth con credenziali demo `demo@rezen.dev / rezen2026`) |

---

## 7. Integrazioni attive

| Integrazione | Scope | Note |
|--------------|-------|------|
| **Anthropic Claude API** | AI multi-agente interno all'app | SDK 0.90 |
| **GitHub** | Push/pull codice repo cliente | Octokit app + auth-app + rest |
| **Puck** | Visual page builder UI | Drag & drop |
| **Tiptap** | Rich text editor | Con starter-kit, link extension, ProseMirror |
| **Monaco Editor** | Code editor inline | Stessa engine di VS Code |
| **GSAP** | Animazioni avanzate brand REZEN | |
| **Google Secret Manager** | Secrets | Già usato (eccellente per uno stadio prototype) |
| **jsPDF + jszip** | Export | |

---

## 8. Ruoli applicativi e autorizzazioni

- **Auth**: login + proxy.ts pattern. Credenziali demo dev: `demo@rezen.dev / rezen2026`
- **Ruoli applicativi**: TBD (prototype, da definire prima di produzione)
- ⚠️ **Rules Firestore aperte (prototipo)**: critico chiuderle prima del passaggio in produzione

---

## 9. Vincoli compliance specifici

> Non ancora in playbook §8 (app più recente). Sarà aggiunta quando si avvia hardening sprint.

### Stato compliance (prototype)

Allineato a `compliance-officer/` §2.1:
- ✅ Stadio prototype dichiarato
- ✅ Auth presente (anche se semplice)
- ✅ Google Secret Manager già usato (oltre il default prototype)
- ✅ Region: TBD (verificare se App Hosting deploy in europe-west1)
- ❌ Rules Firestore aperte (corretto per prototype, da chiudere)
- ❌ App Check non configurato
- ❌ MFA: N/A in prototype

### Vincoli per passaggio a produzione

- Chiudere rules Firestore (default-deny)
- Abilitare App Check
- Implementare MFA TOTP day-one (componente standard `auth-production`)
- DPIA per i dati che l'app raccoglierà
- Privacy Policy + Cookie Policy + DPA col cliente
- Setup Sentry + daily backup + cross-project DR

---

## 10. Vincoli di autonomia (override sul default Verumflow)

- **Next.js 16 breaking changes**: questa è la regola critica già nel `AGENTS.md` preesistente — leggere `node_modules/next/dist/docs/` prima di scrivere codice Next 16 (es. middleware → proxy)
- **Visual Page Builder via Puck**: modifiche al pattern dei block / persistenza Firestore richiedono attenzione (impatto su siti già creati)
- **Code AST manipulation** (Babel): modifiche alla pipeline AI-generation richiedono test estesi (generazione codice → siti pubblicati)
- **Rules Firestore aperte (prototype)**: **MAI deployare in produzione cliente senza prima chiudere le rules**

---

## 11. Stakeholder e contatti

| Ruolo | Persona | Note |
|-------|---------|------|
| Cliente proprietario | (da popolare) | TBD se REZEN-Sites è prodotto interno Verumflow o B2B cliente |
| Owner tecnico Verumflow | REZEN | rezencorp@gmail.com |

---

## 12. Link utili

- README: `README.md`
- Documentazione cliente: `GO_LIVE_GUIDE.md`, `PROVIDERS_DECISIONS_V2.md`, `SEO_GAPS_AUDIT.md`, `SPRINT_PLAN_V1_TO_V2.md`, `VALIDATION_REPORT.md`
- AGENTS.md preesistente (regola Next 16 breaking changes): `AGENTS.md`
- ⚠️ `VerumFlow.zip` 12 MB alla root — verificare contenuto
- Storico sprint/audit/report: VerumFlow OS (gestionale) → Documentazione → "REZEN Sites" (staging: verumflow-staging.web.app)

---

## 13. Cronologia revisioni di questo file

| Data | Cosa è cambiato | Da chi |
|------|------------------|--------|
| 2026-07-15 | Refresh post-bootstrap: repo GitHub reale (§1/§12), avviso repo-pilota del Runner Produzione (header), riepilogo scope v2 S5→S15 (§2) | Claude Code (sessione VerumFlow OS Produzione) |
| 2026-05-15 | Bootstrap iniziale — file creato a partire dal template + analisi `package.json` (root + functions) + `apphosting.yaml` + `AGENTS.md` preesistente + README + GO_LIVE_GUIDE | _orchestratore Verumflow |
