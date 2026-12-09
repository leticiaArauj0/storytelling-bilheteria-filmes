# Proveniência dos dados

Registro de onde cada dado veio, como foi coletado e o que foi feito até a base tratada. Fonte das informações: notebook de coleta da Fase 1 (`coleta_tmdb_e_wikipedia.ipynb`), com suas saídas, e o log por evento `docs/_proveniencia.tsv` (cópia do arquivo `dados_brutos/_proveniencia.tsv` gerado pelo notebook).

## 1. Fontes

| Fonte | Método | Endpoint / URL | Licença e termos |
|---|---|---|---|
| TMDb (The Movie Database) | API REST, JSON | `https://api.themoviedb.org/3` (`/discover/movie` e `/movie/{id}` com `append_to_response=credits`) | TMDb API Terms of Use. Atribuição obrigatória: "This product uses the TMDb API but is not endorsed or certified by TMDb." |
| Wikipédia em inglês | Web scraping de HTML (`requests` + `BeautifulSoup`, parser `lxml`) | `https://en.wikipedia.org/wiki/{artigo}` | CC BY-SA 4.0: atribuição e compartilhamento pela mesma licença |
| Wikidata | Consulta SPARQL (apenas para mapear `imdb_id` ao artigo) | `https://query.wikidata.org/sparql`, propriedade `P345` | Dados abertos (CC0) |

Chave de integração entre as fontes: `imdb_id` (casamento exato, sem usar título).

## 2. Parâmetros da coleta

- **TMDb, descoberta:** `/discover/movie` particionado por ano (`primary_release_year`, 1990 a 2025), um ano por consulta paginada, para contornar o limite de 500 páginas por consulta. Filtros: `vote_count.gte=50`, `with_release_type=3` (lançamento em cinema), `include_adult=false`, `sort_by=popularity.desc`, `language=en-US`.
- **TMDb, detalhamento:** cada filme descoberto foi detalhado em `/movie/{id}` com `append_to_response=credits` (orçamento, receita, produtoras, elenco principal, diretor). Os resultados são gravados em disco, um arquivo por filme (checkpoint), o que torna a coleta retomável.
- **Wikipédia:** artigos localizados por consulta SPARQL ao Wikidata (P345, IMDb ID). Boas práticas: `User-Agent` identificado com contato, pausa de 0,5 s entre requisições, `Accept-Encoding: gzip`, até 3 tentativas com espera crescente e tratamento de HTTP 429 (`Retry-After`). O HTML cru de cada artigo foi arquivado compactado (`dados_brutos/wikipedia/html/{imdb_id}.html.gz`).
- **`robots.txt`:** baixado e arquivado com data e hora antes da coleta. O caminho `/wiki/` está liberado para o `User-Agent` do projeto (teste: `/wiki/Inception` permitido; edição e `Special:Random` bloqueados, e não são usados).

## 3. Números da coleta

| Etapa | Resultado |
|---|---|
| Filmes descobertos e detalhados na TMDb (1990–2025) | 27.999 (sem erros registrados) |
| Filmes com `imdb_id` válido | 27.949 (50 descartados por chave ausente ou inválida) |
| Filmes com artigo na Wikipédia (casados pelo Wikidata) | 24.224 de 27.949 (13,3% sem artigo) |
| Páginas da Wikipédia baixadas e interpretadas | 24.224 |
| Base tratada final | 24.224 linhas × 29 colunas |

Observação sobre os contadores do notebook: na última execução (17/09), o notebook reaproveitou os arquivos já salvos em disco (checkpoints), por isso o dicionário agregado de proveniência mostra `total_requisicoes: 0`. As requisições à API foram feitas na primeira execução (7/09), conforme o log abaixo.

## 4. Linha do tempo (do log `_proveniencia.tsv`, horários em UTC)

| Data | O que aconteceu |
|---|---|
| 07/09/2026, 15:16 a 15:21 | Descoberta TMDb: 36 arquivos `discover_por_ano/1990.json` a `2025.json` |
| 07/09, 16:51 | Detalhamento de 20.730 filmes novos (`detalhes_por_filme/*.json`); os demais já estavam em checkpoint |
| 07/09, 16:53 e 16:59 | Snapshot bruto consolidado (27.999 filmes) e extração estruturada (CSV e JSON) |
| 07/09, 17:00 e 17:08 | `robots.txt` da Wikipédia arquivado e verificado, antes do scraping |
| 07/09, 17:32 | Mapeamento `imdb_id` → artigo da Wikipédia (24.224 de 27.949 casados) |
| 08/09, 09/09 e 11/09 | Reexecuções de consolidação, `robots.txt` e mapeamento sobre os checkpoints; em 11/09 saem a extração da Wikipédia, a proveniência agregada do scraping e o comparativo de viés de cobertura |
| 17/09, 02:12 a 02:14 | Reexecução completa: extração da Wikipédia, viés de cobertura, base tratada, diário de decisões de limpeza e esqueleto do dicionário |
| 17/09, 03:12 a 03:14 | Última execução, que gerou a base tratada final (`base_tratada_20260917T031403Z`) |

## 5. Arquivos gerados

| Camada | Arquivos |
|---|---|
| Bruto TMDb | `dados_brutos/discover_por_ano/{ano}.json`, `dados_brutos/detalhes_por_filme/{tmdb_id}.json`, `dados_brutos/tmdb_bruto_consolidado_1990-2025.json` |
| Bruto Wikipédia | `dados_brutos/wikipedia/html/{imdb_id}.html.gz` (24.224 arquivos), `robots_en.wikipedia.org_*.txt`, `_mapa_imdb_wikipedia.json` |
| Extraído | `dados_extraidos/tmdb_extraido_1990-2025_*.csv/.json`, `dados_extraidos/wikipedia_extraido_*.csv` |
| Proveniência | `dados_brutos/_proveniencia.tsv` (por evento), `tmdb_proveniencia_*.json` e `wikipedia/wikipedia_proveniencia_*.json` (agregada) |
| Tratado | `data/processed/base_tratada.parquet` e `.csv`, `docs/decisoes_limpeza.csv`, `docs/dicionario_variaveis.csv` |

Neste repositório, `data/raw/` traz apenas uma amostra (ver `data/raw/README.md`); a base bruta completa é grande demais para o repositório.

## 6. Tratamento e uso

O tratamento (integração por `imdb_id`, zeros da TMDb como ausentes, correção de bugs de extração monetária, tetos de plausibilidade, padronização de distribuidoras) está em `docs/dataset_card.md` e `docs/decisoes_limpeza.csv`.

## 7. Ética e privacidade

A base contém nomes de diretores e elenco principal, figuras públicas em sua atuação profissional, dados já públicos nas fontes. Não há coleta de dados de usuários finais. Não foi aplicada anonimização adicional. O vídeo e os notebooks de análise não exibem nomes de pessoas da base.
