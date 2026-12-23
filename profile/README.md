# Cooperativa de Transportes — GCC188/UFLA

Sistema web de apoio à gestão financeira de uma **cooperativa de transportes**: API REST, interface web (SPA) e ambiente executável em contêineres, desenvolvido na disciplina GCC188 (UFLA, 2026-2). A cooperativa reúne motoristas autônomos (*Cooperados*) que prestam serviços a *Clientes*; ela intermedeia o fluxo financeiro — recebe o pagamento do Cliente, retém a taxa e repassa o valor líquido ao Cooperado — cobrindo contratos com ciclo de aprovação, cronogramas de pagamento, baixas, repasses, despesas e relatórios.

**Documentação:** [README principal e instruções](https://github.com/gcc188-cooperativa/gcc188-docs#readme) · [Levantamento de Requisitos](https://github.com/gcc188-cooperativa/gcc188-docs/blob/master/Requisitos/Levantamento%20de%20Requisitos.pdf) · [Design](https://github.com/gcc188-cooperativa/gcc188-docs/blob/master/Design/Design.pdf) · [Protótipo navegável](https://gcc188-cooperativa.github.io/gcc188-docs/)

## Repositórios

| Repositório | Papel |
| --- | --- |
| [gcc188-docs](https://github.com/gcc188-cooperativa/gcc188-docs) | **Âncora** — requisitos, design, padrões e protótipo de telas |
| [gcc188-api-contract](https://github.com/gcc188-cooperativa/gcc188-api-contract) | Contrato OpenAPI 3.1 (fonte de verdade) e pacotes Java/npm no GitHub Packages |
| [gcc188-backend](https://github.com/gcc188-cooperativa/gcc188-backend) | API REST em Java 25 + Spring Boot 4 + PostgreSQL 18, migrações Flyway e testes |
| [gcc188-front](https://github.com/gcc188-cooperativa/gcc188-front) | Interface web em React 19 + TypeScript + Mantine 9 |
| [gcc188-infra](https://github.com/gcc188-cooperativa/gcc188-infra) | Docker Compose, Caddy, backup, e2e, k6 e observabilidade opcional |

## Início rápido

Requisitos: Docker com Compose ≥ 2.24 ou Podman com provider Compose, e `openssl`.

```bash
git clone https://github.com/gcc188-cooperativa/gcc188-infra.git
cd gcc188-infra
scripts/up.sh dev            # sobe o sistema completo com imagens públicas do GHCR
# Acesse https://localhost:8443 — administrador inicial em secrets/app.bootstrap.admin.email
# senha inicial em secrets/app.bootstrap.admin.password (troca obrigatória no primeiro acesso)
```

Detalhes de operação, produção e recuperação: [runbook](https://github.com/gcc188-cooperativa/gcc188-infra/blob/master/docs/runbook.md).

## Governança e contribuição

- **Modelo de ramos:** Git Flow adaptado em `gcc188-backend` e `gcc188-front` (`master` + `develop`); _trunk-based_ protegido em `gcc188-api-contract` e `gcc188-infra`; `gcc188-docs` é _trunk-based_. Trabalho em ramos curtos (`feat/*`, `fix/*`, `docs/*`, `chore/*`, `ci/*`, `test/*`, `hotfix/*`) integrados por PR revisado.
- **Proteções:** `master` exige PR, verificações obrigatórias, conversas resolvidas e ramo atualizado; `develop` exige PR, verificações obrigatórias e conversas resolvidas; sem _force-push_, exclusão ou bypass de administrador nos ramos protegidos. Com um único mantenedor com escrita, são exigidos 0 revisores aprovadores; com um segundo mantenedor, volta a exigir 1 revisor (PD08). Configuração detalhada no Design, §“Proteções de ramo”.
- **Commits e checks:** _Conventional Commits_ com escopo da área tocada; ganchos locais com lefthook e as mesmas verificações no CI. O workflow reutilizável de governança valida título de PR, commits e origem de PRs para `master`.
- **Tags e imagens:** novas tags seguem `vX.Y.Z` (as tags históricas `V0.1` e `V0.2` da documentação são preservadas). O Release Please cria a tag no release nos repositórios que o usam. Backend e front publicam imagens no GHCR: `X.Y.Z` no release (o front também `X.Y` e `latest`) e `edge`/`sha-<commit>` a partir de `develop`; a infraestrutura fixa as versões em `versions.env`.
- **Rastreabilidade:** cada requisito funcional deve ser ligado ao cartão do Kanban, ao PR e ao commit que o implementa; não reescrever histórico já integrado.

[Como contribuir](CONTRIBUTING.md) · [Política de segurança](SECURITY.md)
