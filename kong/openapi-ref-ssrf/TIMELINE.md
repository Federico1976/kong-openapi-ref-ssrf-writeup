# Timeline

## 2026-05-15 — Setup iniziale

- Creata organizzazione Kong Konnect di test.
- Configurato ambiente locale Kali per test autorizzati.
- Creati control plane e system account per verifiche RBAC.
- Confermati diversi controlli negativi su isolamento ruoli e control-plane.

## 2026-05-15 — Prima evidenza SSRF

- Creato payload OpenAPI con external `$ref`.
- Caricato il payload nel flusso di creazione API in Kong Konnect.
- Osservate interazioni DNS e HTTP verso dominio OAST controllato.
- Confermato `User-Agent: node-fetch/1.0`, indicativo di fetch backend.

## 2026-05-15 — Rafforzamento impatto

- Creato system account con ruolo minimo `APIs / Creator`.
- Verificato che il ruolo minimo può creare API via `POST /v3/apis`.
- Verificato che il ruolo minimo può creare una API version via `POST /v3/apis/{api_id}/versions`.
- Inserito external `$ref` dentro `spec.content`.
- Confermata richiesta HTTP server-side verso `/schema.json` su dominio OAST.

## 2026-05-15 — Report

- Report inviato su HackerOne.
- Titolo: Blind SSRF via OpenAPI external $ref in Kong Konnect API version creation reachable by minimal APIs / Creator role.
- Report chiuso come Duplicate di report precedente relativo alla stessa root cause.

## Note

Il finding è stato tecnicamente valido, ma considerato duplicato perché la root cause era già stata segnalata: dereferenziazione non validata di external OpenAPI `$ref`.
