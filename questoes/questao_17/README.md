[⬅️ Questão 16](../questao_16/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 18](../questao_18/README.md)

---

# 📝 Questão 17 — Aula 17 — Redução de dimensionalidade: PCA e t-SNE

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Agrupamento e redução de dimensionalidade |
| **Referência no Notebook** | Células 17.1 a 17.4; Tabelas 17.1 a 17.5; Figuras 17.1 a 17.4 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Aplica-se o **PCA** às 4 medidas padronizadas, analisando variância explicada (*scree plot*), cargas (*loadings*), projeção 2D e impacto de usar 1 a 4 componentes na Regressão Logística. Em seguida, demonstra-se o **t-SNE** para `perplexity` 5, 20 e 40 e ilustra-se a **maldição da dimensionalidade** de 2 até 1.000 dimensões.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Componente | Variância (%) | Acumulada (%) | `comp_sepala` | `larg_sepala` | `comp_petala` | `larg_petala` |
|---|---:|---:|---:|---:|---:|---:|
| **PC1** | 72,77 | 72,77 | 0,522 | -0,263 | 0,581 | 0,566 |
| **PC2** | 23,03 | 95,80 | 0,372 | 0,926 | 0,021 | 0,065 |
| **PC3** | 3,68 | 99,48 | — | — | — | — |
| **PC4** | 0,52 | 100,00 | — | — | — | — |

---

## ✅ Questão e Respostas

### a) Componentes para >= 99% da variância e perda com 2 componentes (2 pontos)

- São necessários **3 componentes** (`99,48%` de variância acumulada).
- Resumir em 2 componentes mantém `95,80%` e perde **`4,20%`** da variância — justamente detalhes finos que ajudam a separar *versicolor* de *virginica*, fazendo a acurácia da logística cair de `0,958` para `0,917`.

### b) Interpretação de PC1 e PC2 pelas cargas (3 pontos)

- **PC1 (`72,77%`):** combina `comp_petala` (`0,581`), `larg_petala` (`0,566`) e `comp_sepala` (`0,522`) com o mesmo sinal — representa um eixo de **"tamanho geral da flor"**.
- **PC2 (`23,03%`):** dominado por `larg_sepala` (`0,926`) — separa flores de **sépala larga e estreita**, independentemente do tamanho geral.

### c) Três cuidados com o t-SNE e escolha da perplexity (2 pontos)

- **Três cuidados:** (1) testar mais de uma `perplexity` e mais de uma semente; (2) não interpretar literalmente distâncias entre grupos ou seus tamanhos visuais; (3) não usar o t-SNE como entrada de modelos preditivos.
- **Apenas *trustworthiness* basta?** **Não** — as diferenças (`0,990` vs. `0,987`) são mínimas e é preciso avaliar visualmente a figura e sua estabilidade.

### d) Maldição da dimensionalidade em métodos baseados em distância (3 pontos)

A queda da razão $(\text{maior} - \text{menor})/\text{menor}$ de `289,739` (2D) para `0,158` (1.000D) mostra a **concentração de distâncias**: em alta dimensão, todos os pontos ficam quase igualmente distantes, fazendo "perto" e "longe" perderem sentido e degradando k-NN, K-Means e DBSCAN.

---

## 📈 Gráficos desta Questão

### Figura 17.1 — PCA: gráfico de declive (scree plot) da variância explicada

![Figura 17.1 — PCA: gráfico de declive (scree plot) da variância explicada](../../graficos/fig_17_01_pca_scree_plot.png)

🔗 [Abrir imagem em tela cheia (`fig_17_01_pca_scree_plot.png`)](../../graficos/fig_17_01_pca_scree_plot.png)

### Figura 17.2 — Projeção das 150 flores em PC1 × PC2 (espécie e grupos K-Means)

![Figura 17.2 — Projeção das 150 flores em PC1 × PC2 (espécie e grupos K-Means)](../../graficos/fig_17_02_pca_projecao_2d.png)

🔗 [Abrir imagem em tela cheia (`fig_17_02_pca_projecao_2d.png`)](../../graficos/fig_17_02_pca_projecao_2d.png)

### Figura 17.3 — Projeção t-SNE para perplexity 5, 20 e 40

![Figura 17.3 — Projeção t-SNE para perplexity 5, 20 e 40](../../graficos/fig_17_03_tsne_perplexity.png)

🔗 [Abrir imagem em tela cheia (`fig_17_03_tsne_perplexity.png`)](../../graficos/fig_17_03_tsne_perplexity.png)

### Figura 17.4 — Maldição da dimensionalidade: perda de contraste das distâncias

![Figura 17.4 — Maldição da dimensionalidade: perda de contraste das distâncias](../../graficos/fig_17_04_maldicao_dimensionalidade.png)

🔗 [Abrir imagem em tela cheia (`fig_17_04_maldicao_dimensionalidade.png`)](../../graficos/fig_17_04_maldicao_dimensionalidade.png)


---

[⬅️ Questão 16](../questao_16/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 18](../questao_18/README.md)
