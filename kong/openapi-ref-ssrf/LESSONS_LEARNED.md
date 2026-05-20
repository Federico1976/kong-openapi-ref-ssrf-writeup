# Lessons Learned

## Cosa ha funzionato

- Puntare a superfici di import/parser invece che solo a RBAC.
- Usare OpenAPI external $ref come primitiva SSRF.
- Usare OAST/interactsh con subdomini unici per distinguere i campi vulnerabili.
- Separare DNS-only da HTTP SSRF reale.
- Aggiungere un controllo negativo con URL testuali senza $ref.
- Dimostrare il ruolo minimo necessario per sfruttare il comportamento.
- Salvare request/response e payload in modo ordinato.

## Cosa ha reso il report forte

- Il callback HTTP era server-side.
- Il backend usava node-fetch/1.0.
- Il trigger avveniva tramite endpoint API documentabile.
- Il ruolo richiesto era APIs / Creator, non Organization Admin.
- La API version veniva creata con HTTP/2 201.
- Lo $ref esterno veniva conservato nello spec.

## Perché è stato chiuso come Duplicate

Il report è stato considerato duplicato perché la root cause era già stata segnalata: il validatore OpenAPI dereferenzia external $ref senza validazione sufficiente.

Anche se il nostro report mostrava endpoint diverso, ruolo minimo, persistenza dello spec ed evidenza HTTP dettagliata, il fix sarebbe probabilmente lo stesso.

## Pattern riutilizzabile

Questa metodologia va riutilizzata su target SaaS/API che supportano:

- import OpenAPI/Swagger;
- import AsyncAPI;
- import Postman collection;
- import GraphQL schema;
- import YAML/JSON/XML;
- developer portal;
- API documentation rendering;
- service catalog;
- webhook/integration import.

Payload utili:

- $ref remoto HTTP;
- $ref remoto HTTPS;
- $ref con redirect;
- $ref per response schema;
- $ref per parameters;
- $ref per headers;
- externalDocs;
- URL testuali come controllo negativo.

## Regola operativa

Prima di testare internal host, metadata, localhost o reti private, verificare sempre policy e chiedere autorizzazione se necessario.
