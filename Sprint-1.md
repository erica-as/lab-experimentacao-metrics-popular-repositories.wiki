# Sprint 1 (Lab01S01) – Como funciona

## O que a Sprint 1 pede

- **Consulta GraphQL** para **100 repositórios** com todas as métricas das RQs.
- **Requisição automática**: script próprio que chama a API (sem biblioteca de terceiros que consulte o GitHub por você).

## Como o script faz (v0.2.0)

1. **Configuração** — Lê `GITHUB_TOKEN` do `.env` na raiz; usa a URL da API GraphQL.
2. **`STAR_RANGES`** — Define 10 intervalos não sobrepostos de estrelas (ex.: `>=100000`, `70000..99999`, …, `10000..11999`).
3. **Loop sequencial** — Para cada intervalo, monta a `QUERY` com o filtro correspondente e envia um POST independente pedindo 10 repositórios.
4. **Buffer em memória** — Resultados de cada requisição são adicionados à lista `collected`; falhas em um batch não perdem os dados já obtidos.
5. **Retry por batch** — Em caso de erro 502/503/504, aplica backoff exponencial (1 s, 2 s, 4 s…) antes de tentar novamente aquele intervalo.
6. **Resultado final** — 10 requisições × 10 repos = **100 repositórios**, impressos em ordem decrescente de estrelas.

> **Por que sem paginação?** Cada requisição usa um filtro de estrelas distinto como partição, eliminando a necessidade de cursor. Isso reduz a carga por chamada e isola falhas.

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

**O que é:** Falha temporária do servidor do GitHub causada por sobrecarga no backend (não é token nem seu código).

**Por que acontecia antes:** Uma única requisição pedindo 100 repos com múltiplas agregações (PRs, issues, releases) sobrecarregava o servidor.

**Como a v0.2.0 resolve:** Cada batch pede apenas 10 repos com um filtro de estrelas específico. A carga é menor, as respostas chegam mais rápido e, se um batch falhar, apenas ele é tentado novamente — sem perder o que já foi coletado.

**O que fazer se ainda ocorrer:** Aguardar alguns minutos e rodar novamente; conferir [GitHub Status](https://www.githubstatus.com/).

[← Voltar ao início](Home)
