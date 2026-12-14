# Como contribuir — GCC188/UFLA

Este documento vale para todos os repositórios da organização `gcc188-cooperativa`.

## Fonte de verdade

1. `gcc188-docs/Design/Design.typ` (e o PDF) é a fonte normativa.
2. O README do repositório específico detalha o ciclo de vida local.
3. Se o código divergir da documentação, **pare e abra uma discussão** antes de “corrigir”
   um dos lados por conta própria.

## Modelo de ramos

| Repositórios | Modelo | Ramos de longa vida |
|---|---|---|
| `gcc188-backend`, `gcc188-front` | Git Flow adaptado | `master` (release) e `develop` (integração) |
| `gcc188-api-contract`, `gcc188-infra` | _Trunk-based_ protegido | `master` |
| `gcc188-docs` | _Trunk-based_ | `master` |

Ramos de trabalho: `feat/*`, `fix/*`, `docs/*`, `chore/*`, `ci/*`, `test/*`, `hotfix/*`.
`feature/*` não é usado. A vida útil alvo é de até dois dias úteis.

- Integração em `develop` (quando existir): PR + _squash merge_.
- Promoção `develop → master`: PR + _merge commit_.
- Retorno `master → develop`: PR + _merge commit_.
- Nos repositórios _trunk-based_: PR + _squash merge_ em `master`.

## Commits e PRs

- _Conventional Commits_: `tipo(escopo): descrição (RF/RNF-xxx)`.
- Título do PR no mesmo padrão; um PR coeso por workstream.
- Todo PR deve citar o cartão do Kanban e os requisitos atendidos.
- Não reescrever histórico já integrado; não usar _force-push_ em `master`/`develop`.

## Revisão

- O Design (PD08) prevê um revisor que não seja o autor em cada PR.
- Enquanto houver um único autor humano com permissão de escrita, as proteções de ramo
  exigem **0 revisores aprovadores**; o GitHub não permite que o autor aprove o próprio PR.
- Quando houver uma segunda pessoa com escrita, a proteção volta a exigir **1 revisor**.

## Verificações

- Rode os ganchos locais (`lefthook`) e os mesmos checks do CI antes de abrir o PR.
- O CI é a garantia; um check vermelho não deve ser ignorado nem contornado com bypass de
  administrador.
- Cobertura, lint, tipos, testes de contrato e e2e conforme o repositório.

## Releases

- `gcc188-api-contract`, `gcc188-backend`, `gcc188-front` e `gcc188-infra` usam Release
  Please (quando aplicável) e tags `vX.Y.Z`.
- `gcc188-docs` usa baselines manuais documentadas, também no padrão `vX.Y.Z`.
- Não apagar tags ou releases; corrija com uma nova versão.

## Segurança

Vulnerabilidades devem ser reportadas conforme `SECURITY.md`, não em issue pública.
