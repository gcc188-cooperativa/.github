# Cooperativa de Transportes — GCC188/UFLA

Sistema web de apoio à gestão financeira de uma **cooperativa de transportes**: API REST, interface web (SPA) e ambiente executável em contêineres, desenvolvido na disciplina GCC188 (UFLA, 2026-2). A cooperativa reúne motoristas autônomos (*cooperandos*) que prestam serviços de transporte a *clientes*; ela intermedeia o fluxo financeiro — recebe o pagamento do cliente, retém a taxa e repassa o valor líquido ao cooperando — cobrindo contratos com ciclo de aprovação, cronogramas de pagamento, baixas, repasses, despesas e relatórios.

## Estrutura da organização

O projeto é uma organização com cinco repositórios (decisão D03/Δ01 do Design):

| Repositório | Conteúdo |
|---|---|
| [gcc188-docs](https://github.com/gcc188-cooperativa/gcc188-docs) | **Âncora** — requisitos, design e protótipo de telas; README principal com instruções de uso, tecnologias e desvios declarados |
| [gcc188-api-contract](https://github.com/gcc188-cooperativa/gcc188-api-contract) | Contrato OpenAPI 3.1 da API (fonte de verdade; gera pacotes Java/npm) |
| [gcc188-backend](https://github.com/gcc188-cooperativa/gcc188-backend) | API REST (Java 25 + Spring Boot 4, PostgreSQL 18), migrações e testes |
| [gcc188-front](https://github.com/gcc188-cooperativa/gcc188-front) | Interface web (React 19, Mantine 9) — telas, rotas e testes implementados |
| [gcc188-infra](https://github.com/gcc188-cooperativa/gcc188-infra) | Docker Compose, Caddy, backup, e2e e observabilidade |

Protótipo navegável das telas por perfil: <https://gcc188-cooperativa.github.io/gcc188-docs/>

## Regras de uso do Git (tarefa #21)

- **Modelo de ramos:** Git Flow adaptado em `gcc188-backend` e `gcc188-front` (`master` + `develop`, promoção por _merge commit_); _trunk-based_ protegido em `gcc188-api-contract` e `gcc188-infra` (apenas `master`); `gcc188-docs` é _trunk-based_. Trabalho em ramos curtos (`feat/*`, `fix/*`, `docs/*`, `chore/*`, `ci/*`, `test/*`, `hotfix/*`), integrados por PR revisado.
- **Proteções:** `master` (backend, front) exige PR, verificações obrigatórias, conversas resolvidas e ramo atualizado; `develop` exige PR, verificações obrigatórias e conversas resolvidas; em todos os ramos protegidos, sem _force-push_, exclusão ou bypass de administrador. Enquanto houver um único autor humano com escrita, os PRs exigem 0 revisores aprovadores; com um segundo mantenedor, volta a exigir 1 revisor (PD08, exceção registrada no `CONTRIBUTING.md`). A configuração detalhada fica no Design, §“Proteções de ramo”.
- **Commits:** _Conventional Commits_ `tipo(escopo): descrição`, com o escopo da área tocada (ex.: `docs(design)`, `feat(usuarios)`, `test(contrato)`). Ganchos locais com lefthook e as mesmas verificações no CI.
- **Tags:** novas tags seguem `vX.Y.Z`; as tags históricas `V0.1` e `V0.2` da documentação são preservadas. Publicar somente após integrar e testar; o Release Please cria a tag no release (nos repositórios que o usam).
- **Imagens:** backend e front publicam imagens no GHCR: tags de versão no release (`X.Y.Z`; o front também publica `X.Y` e `latest`) e `edge`/`sha-<commit>` a partir de `develop`. A infraestrutura fixa as versões em `versions.env`.
- **Rastreabilidade:** cada requisito funcional deve ser ligado ao cartão do Kanban, ao PR e ao commit que o implementa; não reescrever histórico já integrado.
