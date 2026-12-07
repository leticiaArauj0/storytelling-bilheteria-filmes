# Dataset Card: Bilheteria de Estreia de Filmes (TMDb e Wikipédia)

Letícia Araújo de Oliveira, Ruthelene Rodrigues Farias, Jonathas Monteiro da Trindade, Beatriz Quaresma Athaide. Instituto de Computação, UFAM.

> Versão em Markdown do Dataset Card entregue na Fase 1 (PDF original: `Dataset_card.pdf`). Conteúdo conferido com o PDF; ver o PDF para a lista completa de referências.

## 1. Identificação
- **Base:** Bilheteria de Estreia de Filmes (TMDb e Wikipédia).
- **Escopo:** filmes de cinema lançados entre 1990 e 2025, com atributos de produção (orçamento, elenco, gêneros, estúdio) e desempenho de bilheteria.
- **Pergunta motivadora:** é possível prever a bilheteria de um filme a partir de atributos conhecidos antes do lançamento?
- **Coleta:** 07 a 11 de setembro de 2026.

## 2. Fontes e proveniência
- **TMDb** (API REST, `/discover/movie` por ano com `vote_count.gte=50` e `with_release_type=3`, depois `/movie/{id}` com `append_to_response=credits`). Termos: TMDb API Terms of Use; atribuição obrigatória ("This product uses the TMDb API but is not endorsed or certified by TMDb.").
- **Wikipédia em inglês** (scraping com requests + BeautifulSoup; artigos localizados via SPARQL no Wikidata, propriedade P345). `robots.txt` verificado e arquivado; pausa de 0,5 s entre requisições. Licença CC BY-SA 4.0.
- **Chave de integração:** `imdb_id` (casamento exato, sem comparar títulos). 50 registros do lado TMDb descartados por chave ausente/inválida; dos 27.949 filmes com chave válida, 3.725 (13,3%) não têm artigo na Wikipédia e ficaram fora da base tratada.

## 3. Dicionário de variáveis
Ver `docs/dicionario_variaveis.csv` (29 colunas, com tipo, descrição, unidade e % de preenchimento).

## 4. Volume e granularidade
24.224 linhas × 29 colunas. Cada linha é um filme de cinema presente na TMDb e na Wikipédia em inglês, lançado entre 1990 e 2025 com pelo menos 50 avaliações na TMDb.

## 5. Limitações e decisões
- `estreia_usd` preenchida em apenas 17,0% da base (extraída de texto livre); `orcamento_usd` 49,2% e `bilheteria_total_usd` 62,1%.
- Viés de cobertura MNAR: filmes sem artigo na Wikipédia têm menos avaliações (mediana 80 vs 192), menor popularidade (1,64 vs 2,89), menos inglês (46,5% vs 64,3%) e menos produção nos EUA (27,0% vs 42,4%). A base favorece produções populares, anglófonas e americanas.
- Zeros em `orcamento_tmdb`, `receita_tmdb` e `duracao_min` viraram ausentes (14.119, 12.595 e 17 registros).
- Valores em moeda diferente de USD (1.548 em orçamento, 1.159 em bilheteria) não foram convertidos.
- Quatro bugs de regex de valores monetários foram corrigidos na auditoria manual.
- Tetos de plausibilidade: `estreia_usd` e `orcamento_usd` > US$ 500 mi e `bilheteria_total_usd` > US$ 3,5 bi foram invalidados.
- Divergência de orçamento TMDb × Wikipédia (n = 7.128) mantida em `divergencia_orcamento`: 75,9% idêntico, 6,7% próximo, 12,8% divergente, 5,2% conflitante.
- `wiki_distribuidora` padronizada (6.943 → 6.937 valores distintos).
- Detalhamento das decisões de limpeza: `docs/decisoes_limpeza.csv`.

## 6. Considerações éticas
Contém nomes de diretores e elenco principal (figuras públicas, dados já públicos nas fontes; sem anonimização adicional). A TMDb exige atribuição e proíbe sugerir certificação; a Wikipédia (CC BY-SA 4.0) exige atribuição e compartilhamento pela mesma licença. `robots.txt` verificado e arquivado antes da coleta.
