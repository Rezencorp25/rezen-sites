# CLAUDE.md — REZEN-Sites

> **Ruolo del file:** ponte minimal verso l'orchestrazione Verumflow. **NON contiene regole multi-agent** (vivono nell'infrastruttura). Solo riferimenti + cenni specifici dell'app.
> **Ultimo aggiornamento:** 2026-05-15 (sostituisce il precedente `@AGENTS.md` redirect; storico in `sessioni/2026-05-15_bootstrap-iniziale.md`)

---

## Lavori con questo repository?

Questa app è **ingaggiata nell'orchestrazione Verumflow**.

**Prima di qualunque task**, leggi in ordine:

1. `~/Projects/Verumflow Infrastruttura/CLAUDE.md` (regole master orchestrazione)
2. `APP_CONTEXT.md` (questa cartella — scheda identità REZEN: stack Next.js 16, shadcn, Anthropic SDK, Puck, eccezioni)
3. `STATE.md` (questa cartella — stato vivo, backlog, pre-requisiti go-live)
4. `SESSION_INDEX.md` (questa cartella — sessioni precedenti)
5. `AGENTS.md` (questa cartella — regola critica Next.js 16 breaking changes, preservata)

---

## Cenni specifici REZEN-Sites

> Le 5 cose da ricordare *prima* di leggere `APP_CONTEXT.md`.

- **Stadio: `prototype`** (Fase 1 Fondazioni completa) — rules Firestore aperte by-design, **MAI deployare in produzione cliente senza chiuderle**
- **Stack Next.js 16** (eccezione rispetto al default Verumflow React + Vite) — ADR formale da scrivere
- ⚠️ **Next.js 16 breaking changes** — leggi `node_modules/next/dist/docs/` prima di scrivere codice (es. `middleware.ts` → `proxy.ts`). Regola critica preservata in `AGENTS.md`
- **REZEN è l'app più allineata al nuovo stack Verumflow 2026** — già usa Tailwind 4, shadcn, Sonner, Zod, Vitest, Playwright ✅
- **Decisione strategica aperta**: prodotto interno Verumflow o B2B cliente? Definisce timeline hardening sprint

---

## Comandi rapidi (developer reference)

```bash
# Setup
npm install

# Dev
npm run dev                          # Next.js dev server
firebase emulators:start             # emulator suite completa

# Test
npm run test                         # Vitest
npm run test:e2e                     # Playwright

# Seed dati mock
npm run seed                         # tsx

# Build
npm run build

# Deploy (sempre AZIONE CRITICA — vedi ~/Projects/Verumflow Infrastruttura/CLAUDE.md §5)
# Firebase App Hosting (NON hosting classico)
firebase deploy --only apphosting --project rezen-sites-preview

# Credenziali demo dev
# Email: demo@rezen.dev
# Password: rezen2026
```

---

## Convenzioni codebase (REZEN-specific)

- **Next.js 16 App Router**: segmenti `app/(app)`, `app/(auth)`, `app/api`, `app/preview`, `app/sites`
- **proxy.ts** (non `middleware.ts` — Next 16 rename)
- **TypeScript strict + ESLint flat config**
- **Tailwind 4** + **shadcn** (`components.json` config presente) + **tw-animate-css**
- **Toast: Sonner** (allineato Verumflow standard)
- **State: zustand** (eccezione vs Verumflow Context default — ADR opzionale)
- **Form: react-hook-form + Zod** (allineato Verumflow)
- **Animation: GSAP** (vs Verumflow Framer Motion — eccezione documentata)
- **AI features**: `@anthropic-ai/sdk` integrato per workflow multi-agente in-app
- **Visual builder**: `@measured/puck` per drag&drop layout sites generati
- **GitHub integration**: Octokit (app + auth-app + rest) per push/pull repo cliente
- **PDF generation**: `@react-pdf/renderer` server-side (in `functions/`)

---

## File specifici da conoscere

- `app/layout.tsx`, `app/page.tsx`
- `proxy.ts` (era middleware in Next 15)
- `components.json` (shadcn config)
- `apphosting.yaml` (Firebase App Hosting config)
- `firestore.rules`, `storage.rules` (⚠️ **aperte in prototype**, chiudere prima di produzione)
- `AGENTS.md` (regola critica Next 16 preservata)
- `GO_LIVE_GUIDE.md`, `SPRINT_PLAN_V1_TO_V2.md`, `SEO_GAPS_AUDIT.md`, `VALIDATION_REPORT.md`, `PROVIDERS_DECISIONS_V2.md` (doc cliente-facing esistenti)

---

## In caso di dubbio

1. Leggi prima `APP_CONTEXT.md` (specifica)
2. Poi `STATE.md` (stato corrente)
3. Poi `AGENTS.md` (regola Next 16)
4. Poi `~/Projects/Verumflow Infrastruttura/CLAUDE.md` (regole master)
5. Se ancora dubbi → chiedi all'utente prima di procedere.

## Documentazione storica → VerumFlow OS (2026-07-13)

I materiali di lavoro non-codice (sprint, roadmap, release, report/audit, log di sessione) NON sono più in questo repo: sono archiviati nel gestionale proprietario **VerumFlow OS → Documentazione → cartella "REZEN Sites"** (staging: verumflow-staging.web.app; anteprima inline per md/pdf, docx/xls via gemello PDF). Per analizzare sprint precedenti o lavori già fatti, consulta lì — i file locali (sessioni/, docs/, report…) sono stati rimossi dal disco il 2026-07-13, quindi eventuali riferimenti locali in STATE.md/SESSION_INDEX puntano all'archivio del gestionale.
