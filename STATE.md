# STATE — REZEN-Sites

> **Ultimo aggiornamento:** 2026-05-15 (bootstrap Verumflow)

---

## Versione corrente

- **In repo (main)**: v0.1.0 (Fase 1 Fondazioni completa, da README)
- **In produzione**: N/A (prototype)
- **Preview**: Firebase App Hosting `rezen-sites-preview` (europe-west1 da verificare)

---

## Feature attive

| Feature | Stato | Note |
|---------|-------|------|
| Design system Luminous Engine | stable | Tailwind 4 + Inter + gradient |
| Login + proxy.ts auth | stable | Credenziali demo `demo@rezen.dev / rezen2026` |
| Visual Page Builder (Puck) | beta | Drag & drop, persistenza Firestore |
| AI multi-agente interno (Anthropic SDK) | beta | Generazione siti AI-driven |
| Integrazione GitHub (Octokit) | beta | Push/pull repo cliente |
| Rich text editor (Tiptap) | stable | |
| Code editor inline (Monaco) | stable | |
| Seed dati mock | stable | `npm run seed` con tsx |

---

## In corso (sprint corrente)

- Sprint plan documentato in `SPRINT_PLAN_V1_TO_V2.md`
- Validation report: `VALIDATION_REPORT.md`
- SEO gap audit: `SEO_GAPS_AUDIT.md`
- Decisioni providers: `PROVIDERS_DECISIONS_V2.md`

---

## Backlog prioritario

> Backlog evolutivo prototype + preparazione passaggio a hardening sprint.

1. **P1** — Decisione: REZEN-Sites è prodotto interno o B2B cliente? (definisce strategia hardening) — owner: `product-manager-strategy`
2. **P1** — ADR formale su Next.js 16 (vs default Verumflow Vite) — owner: `architecture-specialist`
3. **P2** — Completare fase 2 sprint (vedi `SPRINT_PLAN_V1_TO_V2.md`)
4. **P2** — Implementare SEO gaps identificati in `SEO_GAPS_AUDIT.md`
5. **P2** — Audit decisioni providers (`PROVIDERS_DECISIONS_V2.md`)
6. **P2** — Eventuale migrazione npm → pnpm (allineamento stack Verumflow)

### Pre-requisiti go-live (passaggio a hardening sprint)

- [ ] Chiudere rules Firestore (default-deny) — **bloccante**
- [ ] App Check abilitato + enforced
- [ ] Auth migrare a `auth-production` (MFA TOTP day-one)
- [ ] Implementare Privacy Rights section
- [ ] Implementare Consent Banner
- [ ] Setup Sentry + daily backup + DR cross-project
- [ ] DPIA + Privacy Policy + Cookie Policy + DPA
- [ ] Aggiunta a `compliance/COMPLIANCE_PLAYBOOK.md` §8 (stato app)

---

## Tech debt noto

| Debt | Severità | Note |
|------|----------|------|
| Stack Next.js 16 senza ADR formale | medium | Eccezione documentata, da formalizzare con ADR |
| npm vs pnpm (default Verumflow) | low | Allineamento opportuno ma non urgente |
| `VerumFlow.zip` 12 MB alla root | low | Verificare contenuto, eventualmente rimuovere |

---

## Compliance debt noto

| Debt | Stato | Note |
|------|-------|------|
| Rules Firestore aperte | by-design prototype | **MAI deployare in produzione senza chiudere** |
| Non in playbook §8 | da aggiungere | Quando si avvia hardening sprint |

---

## Problemi noti / bug aperti

(TBD — vedi `VALIDATION_REPORT.md` per audit recente)

---

## Pendenze cliente

- Definire stakeholder / cliente proprietario (TBD se prodotto interno o B2B)

---

## Ultima sessione Verumflow

- **Data**: 2026-05-15
- **Titolo**: bootstrap-iniziale
- **Link al log**: `sessioni/2026-05-15_bootstrap-iniziale.md`
- **Esito**: completato

---

## Prossimo passo proposto

Decisione strategica: REZEN-Sites è prodotto **interno Verumflow** (per uso interno della tua azienda) o **B2B cliente** (da vendere)? La risposta determina:
- Timeline hardening sprint
- Profilo compliance richiesto
- Stakeholder coinvolti
- Priorità relative al backlog
