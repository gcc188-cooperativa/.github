# .github — perfil e governança da organização

Repositório comunitário de `gcc188-cooperativa`. Concentra o perfil exibido na organização, os arquivos comunitários padrão e o workflow reutilizável de governança usado pelos demais repositórios.

## Conteúdo

| Arquivo | Função |
| --- | --- |
| [`profile/README.md`](profile/README.md) | README renderizado em <https://github.com/gcc188-cooperativa> |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Política de ramos, commits, PRs, revisão, verificações e releases |
| [`SECURITY.md`](SECURITY.md) | Canal privado, escopo e prazos para relato de vulnerabilidades |
| [`CODEOWNERS`](CODEOWNERS) | Revisor padrão da organização |
| [`.github/workflows/governanca.yml`](.github/workflows/governanca.yml) | Workflow reutilizável de governança para PRs |
| `.github/ISSUE_TEMPLATE/` e `.github/pull_request_template.md` | Templates padrão de issues e PRs |

## Workflow reutilizável de governança

Os repositórios chamam o workflow em PRs:

```yaml
jobs:
  governanca:
    uses: gcc188-cooperativa/.github/.github/workflows/governanca.yml@master
    with:
      base_branch: ${{ github.base_ref }}
      source_guard: true
    permissions:
      contents: read
      pull-requests: read
      packages: read
```

- `titulo-do-pr`: valida o título com Conventional Commits (`amannn/action-semantic-pull-request`).
- `commitlint`: valida as mensagens de commit do PR com o `commitlint.config.*` do repositório chamador.
- `source-branch-guard`: quando `source_guard: true`, exige que PRs para `master` venham de `develop` ou `release-please--*` (Git Flow de `gcc188-backend` e `gcc188-front`).

Os checks aparecem na proteção de branch prefixados pelo job chamador (ex.: `governanca / titulo-do-pr`). Confirme o nome real em um PR antes de torná-lo obrigatório.

## Links úteis

- [Perfil da organização](profile/README.md)
- [Como contribuir](CONTRIBUTING.md)
- [Política de segurança](SECURITY.md)
- [Design — fonte de verdade](https://github.com/gcc188-cooperativa/gcc188-docs/blob/master/Design/Design.pdf)
