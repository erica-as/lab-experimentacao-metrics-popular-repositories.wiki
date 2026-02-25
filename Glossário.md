# Glossário e conceitos

Introdução aos termos usados na especificação do laboratório.

## Contexto

- **Open-source** — Código público, uso/modificação/redistribuição permitidos (ex.: licenças MIT, GPL). No lab = sistemas populares nesse modelo.
- **GitHub** — Plataforma de repositórios Git. “Repositórios com mais estrelas” = ranqueados pela métrica *stars*.

## GitHub (métricas e artefatos)

| Termo | Significado no lab |
|-------|---------------------|
| **Stars** | Popularidade (botão Star). Indicador de visibilidade, não de qualidade. |
| **Repositório** | Um projeto no GitHub (código, issues, PRs, releases). |
| **Pull request (PR) aceita** | PR que foi **merged**. Proxy de contribuição externa. |
| **Release** | Versão publicada (ex.: v1.0.0). Total de releases = frequência de lançamentos. |
| **Issue fechada / total** | Razão que mede gestão do backlog. |
| **Linguagem primária** | Linguagem predominante no repo (GitHub por linhas de código). |
| **createdAt** | Data de criação do repo → idade do repositório. |
| **updatedAt** | Última atualização → se o projeto está ativo. |

## Pesquisa e metodologia

- **RQ (Research Question)** — Pergunta que o estudo responde com dados. Cada RQ tem uma **métrica**.
- **Métrica** — Grandeza medida (ex.: idade do repo, total de PRs merged).
- **Hipótese informal** — Expectativa antes de ver os dados; no relatório você compara com os resultados.
- **Mediana** — Valor do meio da amostra ordenada. Especificação pede sumarização por medianas.
- **Contagem por categoria** — Para dados nominais (ex.: linguagem); usado em RQ05 e RQ07.
- **Metodologia** — Parte do relatório em que você descreve como coletou e processou os dados.

## API e entrega

- **API** — Interface que o GitHub expõe para programas (HTTP). O lab usa a **API GraphQL**.
- **GraphQL** — Você define os campos desejados; a API devolve só isso. **Query** = texto da consulta.
- **Paginação** — Várias requisições (ex.: 100 itens por vez) para chegar a 1.000 repos.
- **Requisição automática** — Script que chama a API (não uso manual no navegador).
- **.csv** — Formato para guardar os dados (colunas separadas por vírgula).
- **Sprint (Lab01S01, S02, S03)** — Etapas do laboratório com pontuação definida.

[← Voltar ao início](Home)
