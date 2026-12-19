# Como contribuir — GCC188/UFLA

Este documento vale para todos os repositórios da organização `gcc188-cooperativa`.

## Fonte de verdade

1. `gcc188-docs/Design/Design.typ` (e o PDF) é a fonte normativa; o *Levantamento de Requisitos* define o escopo funcional.
2. O README do repositório específico detalha o ciclo de vida local, comandos e verificações.
3. Se o código divergir da documentação, **pare e abra uma discussão** antes de “corrigir” um dos lados por conta própria.

## Modelo de ramos

| Repositórios | Modelo | Ramos de longa vida |
| --- | --- | --- |
| `gcc188-backend`, `gcc188-front` | Git Flow adaptado | `master` (release) e `develop` (integração) |
| `gcc188-api-contract`, `gcc188-infra` | _Trunk-based_ protegido | `master` |
| `gcc188-docs` | _Trunk-based_ | `master` |

Ramos de trabalho: `feat/*`, `fix/*`, `docs/*`, `chore/*`, `ci/*`, `test/*` e `hotfix/*`. O prefixo `feature/*` não é usado. A vida útil alvo é de até dois dias úteis.

- **Git Flow adaptado:** PR de trabalho → `develop` com _squash merge_; promoção `develop → master` por PR e _merge commit_; retorno `master → develop` por PR e _merge commit_.
- **Trunk-based:** PR de trabalho → `master` com _squash merge_.
- PRs para `master` no Git Flow só são aceitos de `develop` ou `release-please--*` (guarda de origem).
- Não reescrever histórico já integrado; não usar _force-push_ em `master`/`develop`.

## Commits e PRs

- _Conventional Commits_: `tipo(escopo): descrição (RF/RNF-xxx)`; os escopos permitidos estão no `commitlint.config.*` de cada repositório.
- Título do PR no mesmo padrão; um PR coeso por workstream, com commits atômicos e sem mudanças não relacionadas.
- Todo PR deve citar o cartão do Kanban, os requisitos atendidos e os passos de validação.
- Use o template do repositório e descreva o impacto em contrato/API, banco/migração, front e infra quando aplicável.

## Revisão

- O Design (PD08) prevê um revisor diferente do autor em cada PR.
- Enquanto houver um único autor humano com permissão de escrita, as proteções de ramo exigem **0 revisores aprovadores**, pois o GitHub não permite que o autor aprove o próprio PR.
- Quando houver uma segunda pessoa com escrita, a proteção volta a exigir **1 revisor**. O `CODEOWNERS` direciona a revisão; conversas devem estar resolvidas antes do merge.

## Verificações

- Rode os ganchos locais (`lefthook`) e os mesmos checks do CI antes de abrir o PR.
- O CI é a garantia: um check vermelho não deve ser ignorado nem contornado com bypass de administrador.
- Cobertura, lint, tipos, testes de contrato e e2e conforme o repositório.

## Releases e imagens

- `gcc188-api-contract`, `gcc188-backend`, `gcc188-front` e `gcc188-infra` usam Release Please e tags `vX.Y.Z`.
- `gcc188-docs` usa baselines manuais documentadas, também no padrão `vX.Y.Z`; as tags históricas `V0.1` e `V0.2` são preservadas.
- Não apagar tags ou releases; corrija com uma nova versão.
- `gcc188-backend` e `gcc188-front` publicam imagens no GHCR (`edge`/`sha-<commit>` a partir de `develop`; versões semver no release); `gcc188-infra` fixa o conjunto testado em `versions.env`.

## Segurança

Vulnerabilidades devem ser reportadas em canal privado conforme [`SECURITY.md`](SECURITY.md), não em issue pública. Nunca commite segredos, `.env`, `secrets/` ou `certs/`.
