# Dados brutos

A base bruta completa (JSONs da TMDb por filme, HTML cru da Wikipédia, arquivos extraídos e a base tratada) tem cerca de 1,2 GB, acima do limite do repositório. Ela está em um único arquivo no Google Drive (acesso por link):

**Base completa (`dados.zip`, ~1,2 GB):** https://drive.google.com/file/d/1fWveinPVCX78aJ85z9IWcr1TJhiDlQtb/view?usp=sharing

**Dataset card (PDF da Fase 1):** https://drive.google.com/file/d/10c-0MHM4w567dxTbhWYyAWfp2J5Alnwy/view?usp=sharing

O que o zip contém, segundo o notebook de coleta: `dados_brutos/` (TMDb por ano e por filme, HTML da Wikipédia, `robots.txt`, log de proveniência), `dados_extraidos/` (CSV/JSON estruturados) e `dados_tratados/` (base final).

Neste repositório:
- `data/processed/base_tratada.parquet` e `.csv`: a base tratada completa (24.224 filmes), usada pelos notebooks.
- `docs/proveniencia.md` e `docs/_proveniencia.tsv`: de onde veio cada arquivo e quando.
- `docs/dataset_card.md`: descrição, limitações e decisões de limpeza.

## Amostra bruta incluída aqui
Amostra aleatória (semente 42) de 1.000 filmes, com os mesmos filmes nas duas fontes:
- `amostra_tmdb_extraido_1000.csv`: extração estruturada da TMDb (`tmdb_extraido_1990-2025_20260917T031255Z.csv`, 27.999 filmes).
- `amostra_wikipedia_extraido_1000.csv`: extração estruturada da Wikipédia (`wikipedia_extraido_20260917T031316Z.csv`, 24.224 filmes).
- `vies_cobertura_wikipedia.csv`: comparativo de filmes com e sem artigo na Wikipédia (arquivo completo, 2 linhas).
Os arquivos completos estão no `dados.zip` do Drive.
