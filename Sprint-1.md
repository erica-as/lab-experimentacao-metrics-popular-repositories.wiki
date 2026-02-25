# Sprint 1 (Lab01S01) – Como funciona

## O que a Sprint 1 pede

- **Consulta GraphQL** para **100 repositórios** com todas as métricas das RQs.
- **Requisição automática**: script próprio que chama a API (sem biblioteca de terceiros que consulte o GitHub por você).

## Como o script faz

1. **Configuração** — Lê `GITHUB_TOKEN` do `.env` na raiz; usa a URL da API GraphQL.
2. **Query GraphQL** — Envia um POST com o texto da query (search, first: 100, campos das RQs).
3. **Requisição** — Usa `requests` só para HTTP; a query está no código → atende à restrição.
4. **Resposta** — Lê `data.search.nodes` e imprime um resumo.

## Aderência às RQs (campos na query)

| RQ | Métrica | Campo GraphQL |
|----|---------|----------------|
| RQ01 | Idade do repo | `createdAt` |
| RQ02 | PRs aceitas | `pullRequests(states: MERGED) { totalCount }` |
| RQ03 | Total de releases | `releases { totalCount }` |
| RQ04 | Última atualização | `updatedAt` |
| RQ05 | Linguagem primária | `primaryLanguage { name }` |
| RQ06 | Issues fechadas / total | `issues { totalCount }` e `issues(states: CLOSED) { totalCount }` |

A razão da RQ06 é calculada depois (fechadas ÷ total).

## Erro 502

**O que é:** Falha temporária do servidor do GitHub (não é token nem seu código).

**O script:** Tenta de novo até 3 vezes com espera entre tentativas.

**O que fazer:** Rodar de novo depois de alguns minutos; conferir [GitHub Status](https://www.githubstatus.com/).

[← Voltar ao início](Home)
