# Política de segurança

## Como reportar

Não abra issue pública para vulnerabilidades. Use o canal privado do GitHub
(**Security → Report a vulnerability**) no repositório afetado ou entre em contato com o
mantenedor `@ArthurValadaresUFLA`.

Inclua:

- repositório e versão/tag afetados;
- passos de reprodução;
- impacto (confidencialidade, integridade, disponibilidade);
- sugestão de correção, se houver.

## Escopo

- `gcc188-api-contract`, `gcc188-backend`, `gcc188-front`, `gcc188-infra` e `gcc188-docs`.
- Imagens e pacotes publicados pela organização no GHCR/GitHub Packages.
- Segredos, autenticação, autorização, CSRF, injeção, upload e dependências.

## Versões suportadas

Apenas a última release estável de cada repositório recebe correções de segurança.
Versões anteriores podem ser corrigidas por decisão do mantenedor, com nova tag.

## Prazo

O mantenedor confirmará o recebimento em até 5 dias úteis e informará a previsão de
correção. Não há programa de recompensa.
