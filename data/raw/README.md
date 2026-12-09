# Dados brutos

A base bruta completa (JSONs da TMDb por filme, HTML cru da Wikipédia, arquivos extraídos e a base tratada) tem cerca de 1,2 GB, acima do limite do repositório. Ela está em um único arquivo no Google Drive (acesso por link):

**Base completa (`dados.zip`, ~1,2 GB):** https://drive.google.com/file/d/1fWveinPVCX78aJ85z9IWcr1TJhiDlQtb/view?usp=sharing

**Dataset card (PDF da Fase 1):** https://drive.google.com/file/d/10c-0MHM4w567dxTbhWYyAWfp2J5Alnwy/view?usp=sharing

O que o zip contém, segundo o notebook de coleta: `dados_brutos/` (TMDb por ano e por filme, HTML da Wikipédia, `robots.txt`, log de proveniência), `dados_extraidos/` (CSV/JSON estruturados) e `dados_tratados/` (base final).

Neste repositório:
- `data/processed/base_tratada.parquet` e `.csv`: a base tratada completa (24.224 filmes), usada pelos notebooks.
- `docs/proveniencia.md` e `docs/_proveniencia.tsv`: de onde veio cada arquivo e quando.
- `docs/dataset_card.md`: descrição, limitações e decisões de limpeza.
