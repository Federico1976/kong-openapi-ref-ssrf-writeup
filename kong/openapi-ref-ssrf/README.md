# Analisi privata — Blind SSRF via OpenAPI external $ref in Kong Konnect

## Confidentiality Notice

Questo documento è un archivio personale privato relativo a un report inviato tramite programma bug bounty privato.

Non deve essere pubblicato, condiviso, indicizzato o divulgato senza autorizzazione scritta del programma/vendor.

Tutti i token, identificativi sensibili e artefatti operativi devono essere rimossi o redatti.

## Stato

Report chiuso come Duplicate.

## Titolo originale

Blind SSRF via OpenAPI external $ref in Kong Konnect API version creation reachable by minimal APIs / Creator role

## Root cause

Il backend Kong Konnect dereferenzia external OpenAPI $ref durante il processing di specifiche OpenAPI, generando richieste HTTP server-side verso URL controllati dall'attaccante.

## Nota

Questo materiale è solo per studio personale, archiviazione privata e miglioramento metodologico.
