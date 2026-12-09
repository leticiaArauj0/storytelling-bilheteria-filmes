# Storytelling com Dados: da EDA ao modelo

Projeto da disciplina Ciência de Dados (UFAM). Pergunta: o que ajuda a estimar a bilheteria de um filme antes da estreia? Base: 24.224 filmes (1990–2025) coletados da TMDb e da Wikipédia em inglês.

**Integrantes:** Beatriz Quaresma Athaide, Jonathas Monteiro da Trindade, Letícia Araújo de Oliveira, Ruthelene Rodrigues Farias.

## Estrutura
- `relatorio.md`: relatório (persona, Big Idea, storyboard)
- `notebooks/01_eda.ipynb`: análise exploratória (7 seções)
- `notebooks/02_modelagem.ipynb`: modelagem, interpretação, agrupamento e figuras do vídeo
- `data/processed/`: base tratada (`base_tratada.parquet` / `.csv`)
- `figures/`: figuras geradas pelos notebooks
- `docs/`: `dataset_card.md`, `dicionario_variaveis.csv`, `decisoes_limpeza.csv`
- `requirements.txt`

Base bruta completa (~1,2 GB) e dataset card em PDF: ver `data/raw/README.md` (links do Google Drive).

## Como rodar
`pip install -r requirements.txt` e execute os notebooks em ordem (01, depois 02), a partir da raiz do repositório ou da pasta `notebooks/`. Funciona também no Colab (suba a pasta `data/processed/`).

## Atribuição e licenças
Este produto usa a API da TMDb, mas não é endossado nem certificado pela TMDb. Conteúdo derivado da Wikipédia em inglês, sob CC BY-SA 4.0; derivados compartilhados sob a mesma licença. Detalhes em `docs/dataset_card.md`.
