# Storytelling com dados: bilheteria de filmes

## 1. Identificação

- Membros: Beatriz Quaresma Athaide (22552431), Jonathas Monteiro da Trindade (22551921), Letícia Araújo de Oliveira (22551146), Ruthelene Rodrigues Farias (22552011)
- Tema da base: bilheteria de filmes (TMDb + Wikipédia), 24.224 filmes, 1990–2025
- Houve ampliação da base? Não. A modelagem não mostrou erro sistemático que exigisse uma fonte nova.
- Link do vídeo (não listado): https://www.youtube.com/watch?v=iZDh2L_OFMY (3 min 34 s)

## 2. Pergunta, persona e Big Idea

- Pergunta norteadora: dado o que se sabe sobre um filme antes do lançamento (orçamento, gêneros, elenco, estúdio, se pertence a uma franquia e a janela do calendário em que estreia), é possível estimar a bilheteria mundial total que ele vai arrecadar?
- Persona: um(a) analista júnior de uma distribuidora, que precisa recomendar em que janela do calendário lançar um filme de orçamento já definido.
- Big Idea (uma frase): O orçamento é o que mais pesa para estimar a bilheteria antes da estreia; franquia e calendário acrescentam pouco, e o erro típico de ~4x faz do modelo uma estimativa de ordem de grandeza, não uma promessa.
- ABT:
  - E todo ano chegam milhares de filmes brigando pela atenção do público.
  - MAS filmes de franquia têm bilheteria mediana ~8x maior que filmes avulsos na comparação direta, sem controlar pelo orçamento (US$ 35,9 milhões vs. US$ 4,4 milhões), e ainda assim, ao prever a bilheteria, o orçamento pesa muito mais: embaralhar o orçamento derruba o R² em 0,68, enquanto embaralhar a franquia derruba só 0,04.
  - PORTANTO a persona pode usar o modelo para estimar a ordem de grandeza do retorno de um filme com orçamento já definido, mas não deve esperar que ele indique a melhor janela: o calendário quase não muda a previsão (temporada 0,000, concorrentes 0,002 e mês 0,003 na permutação).

## 3. Storyboard

| # | Tempo | Ato | O que é dito (resumo) | Gráfico | Origem |
|---|---|---|---|---|---|
| 1 | 0:04–0:29 | Gancho | "Na comparação direta, um filme de franquia arrecada, na mediana, 8 vezes mais que um filme avulso. Será que dá para saber quanto o seu vai render antes de lançar?" | Número em destaque (US$ 35,9 mi vs. US$ 4,4 mi) | 02_modelagem.ipynb, seção 11 (`figures/video_01_gancho_franquia.png`); base: 01_eda.ipynb, seção 6.3 |
| 2 | 0:29–0:59 | Contexto | Bilheteria é muito desigual: a maioria dos filmes arrecada pouco e poucos arrecadam muito | Distribuição da bilheteria (escala log) | 02_modelagem.ipynb, seção 11 (`figures/video_02_contexto_distribuicao.png`); base: 01_eda.ipynb, seção 5 |
| 3 | 0:59–1:24 | Contexto | Quanto mais caro o filme, maior a bilheteria, de forma consistente (Spearman 0,69) | Dispersão orçamento × bilheteria | 02_modelagem.ipynb, seção 11 (`figures/video_03_contexto_orcamento.png`); base: 01_eda.ipynb, seção 6.1 |
| 4 | 1:24–2:02 | Tensão | Na comparação direta, filmes de fim de ano arrecadam ~1,9x mais que os de lançamento regular (mediana de US$ 9,7 mi vs. US$ 5,1 mi) e filmes de franquia ~8x mais. Parte disso é só orçamento maior (mediana de US$ 17 mi no fim de ano vs. US$ 12 mi no regular). Quando o modelo já conhece o orçamento, a janela quase não muda a previsão; a concorrência na semana tem associação fraca (Spearman −0,17) | Caixa bilheteria × franquia; bilheteria × temporada | 02_modelagem.ipynb, seção 11 (`figures/video_04_tensao_temporada.png`, `figures/video_05_tensao_calendario_modelo.png`); base: 01_eda.ipynb, seções 6.3 e 6.4 |
| 5 | 2:02–2:34 | Resolução | Um modelo com só informação pré-lançamento erra por um fator típico de ~4x; o chute "sempre a mediana" erra ~9x | Previsto × real | 02_modelagem.ipynb, seção 11 (`figures/video_06_resolucao_previsto_real.png`); base: seção 7 |
| 6 | 2:34–2:59 | Resolução | O que mais pesa na previsão é o orçamento; depois dele nenhuma variável pesa muito (idioma, duração, gêneros e franquia ficam entre 0,04 e 0,06 na permutação) e o calendário quase não pesa | Importância por permutação | 02_modelagem.ipynb, seção 11 (`figures/video_07_resolucao_importancia.png`); base: seção 8 |
| 7 | 2:59–3:29 | Desfecho | Com o orçamento definido, a data de estreia não é a alavanca. Use o modelo para ter uma ordem de grandeza do retorno (erra ~4x), não para prometer retorno nem para escolher a data; associação não é causa; só ~67% dos filmes do modelo têm orçamento informado | Texto/síntese | 02_modelagem.ipynb, seção 11 (`figures/video_08_desfecho.png`, que no vídeo aparece em versão animada); base: seção 10 |

Abertura (0:00–0:04) e encerramento com créditos (3:29–3:34) completam o vídeo; os tempos acima são os do vídeo publicado.

## 4. Resultado e limitações

- Modelo que foi para o vídeo e por quê: Gradient Boosting (`HistGradientBoostingRegressor`), por ter o melhor desempenho na validação cruzada (5 dobras no treino: R² 0,51 vs. 0,46 do Ridge; MAE 0,61 vs. 0,65 em log10), confirmado no conjunto de teste (R² 0,51 vs. 0,47).
- Resultado em linguagem leiga (mesmos números do notebook): erra por um fator típico de ~4x, para mais ou para menos (o chute pela mediana erra ~9x); explica cerca de 51% da variação do log da bilheteria em filmes que o modelo nunca viu. Em 80% dos filmes o erro fica abaixo de ~9x.
- Métricas no teste (em log10 da bilheteria): erro médio absoluto (MAE) de 0,62 e RMSE de 0,87 no Gradient Boosting, contra 0,96 e 1,26 do chute pela mediana; o Ridge fica em 0,66 e 0,91.
- Limitações:
  - importância de variável não é causa;
  - o orçamento está preenchido em 49,2% da base e em ~67% dos filmes usados no modelo (10.063 de 15.047); os demais entram com mediana + indicador de ausência;
  - bilheteria preenchida em 62,1% da base (viés de cobertura);
  - o erro é grande, e o modelo superestima filmes de bilheteria muito baixa: no quintil inferior ele prevê, em média, ~12x mais do que o filme de fato arrecadou;
  - a pergunta cita elenco e estúdio, mas o modelo não os usa: elenco, diretor, distribuidora e produtoras ficaram fora desta versão por serem texto livre de cardinalidade muito alta; o modelo usa orçamento, duração, ano e mês de lançamento, concorrentes na semana, franquia, temporada, idioma e gêneros;
  - `concorrentes_na_semana` foi calculada só com os filmes da própria base, que não cobre todos os lançamentos reais; por isso a associação com o calendário é medida de forma limitada;
  - os valores estão em dólares nominais (1990–2025); o ano de lançamento e a inflação não foram corrigidos (retirar calendário e ano muda o R² de 0,513 para 0,503, efeito pequeno);
  - sem ajuste de hiperparâmetros nem teste estatístico entre os modelos.

## 5. Contribuições individuais

| Membro | O que fez |
|---|---|
| Beatriz Quaresma Athaide | Revisou os arquivos (notebooks, dados e documentos) e o relatório. Narrou as cenas 5 e 6 do vídeo (resolução). |
| Jonathas Monteiro da Trindade | Revisou os arquivos (notebooks, dados e documentos) e o relatório. Narrou as cenas 3 e 4 do vídeo (contexto e tensão). |
| Letícia Araújo de Oliveira | Fez os notebooks `01_eda.ipynb` e `02_modelagem.ipynb`. Narrou as cenas 1 e 2 do vídeo (gancho e contexto). |
| Ruthelene Rodrigues Farias | Fez o esboço do relatório. Narrou a cena 7 do vídeo (desfecho). |

Narração do vídeo: Letícia (cenas 1 e 2), Jonathas (cenas 3 e 4), Beatriz (cenas 5 e 6) e Ruthelene (cena 7).
