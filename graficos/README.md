[🏠 Voltar ao README Principal](../README.md) | [📑 Índice de Questões](../questoes/README.md) | [💻 Notebook Colab](../notebooks/README.md)

---

# 📊 Galeria de Gráficos (Enumerados de Figura 3.1 a Figura 19.1)

Todos os **33 gráficos** abaixo foram gerados automaticamente pela execução reproduzível do notebook oficial com `SEED = 42` e organizados seguindo exatamente a numeração das aulas e questões da **Avaliação AV03**.

## 🔗 Índice Rápido das Figuras

| # | Numeração | Questão / Aula | Descrição | Link Direto |
|---:|---|---|---|---|
| 01 | **Figura 3.1** | [Questão 03](../questoes/questao_03/README.md) | Distribuição das quatro medidas (histogramas e boxplots por espécie) | [🖼️ Abrir imagem](./fig_03_01_distribuicao_medidas.png) |
| 02 | **Figura 3.2** | [Questão 03](../questoes/questao_03/README.md) | Dispersão entre pares de medidas, colorida pela espécie | [🖼️ Abrir imagem](./fig_03_02_dispersao_pares.png) |
| 03 | **Figura 3.3** | [Questão 03](../questoes/questao_03/README.md) | Matriz de correlação entre as medidas (base toda vs. só setosa) | [🖼️ Abrir imagem](./fig_03_03_correlacao_medidas.png) |
| 04 | **Figura 4.1** | [Questão 04](../questoes/questao_04/README.md) | Boxplots da base original destacando candidatos a outlier (IQR) | [🖼️ Abrir imagem](./fig_04_01_boxplots_outliers_iqr.png) |
| 05 | **Figura 5.1** | [Questão 05](../questoes/questao_05/README.md) | As quatro medidas antes e depois do escalonamento | [🖼️ Abrir imagem](./fig_05_01_escalonamento_medidas.png) |
| 06 | **Figura 6.1** | [Questão 06](../questoes/questao_06/README.md) | Diagnóstico da Regressão Linear (modelo 3): previsto × real e resíduos | [🖼️ Abrir imagem](./fig_06_01_diagnostico_regressao_linear.png) |
| 07 | **Figura 7.1** | [Questão 07](../questoes/questao_07/README.md) | Função sigmoide e fronteira de decisão da Regressão Logística | [🖼️ Abrir imagem](./fig_07_01_sigmoide_fronteira_logistica.png) |
| 08 | **Figura 8.1** | [Questão 08](../questoes/questao_08/README.md) | k-NN: acurácia no treino e na validação em função de k | [🖼️ Abrir imagem](./fig_08_01_knn_varredura_k.png) |
| 09 | **Figura 8.2** | [Questão 08](../questoes/questao_08/README.md) | Árvore de Decisão: acurácia no treino e na validação por profundidade | [🖼️ Abrir imagem](./fig_08_02_arvore_profundidade.png) |
| 10 | **Figura 8.3** | [Questão 08](../questoes/questao_08/README.md) | Árvore de Decisão escolhida (regras, Gini e classes) | [🖼️ Abrir imagem](./fig_08_03_arvore_decisao.png) |
| 11 | **Figura 9.1** | [Questão 09](../questoes/questao_09/README.md) | Importância das medidas na Random Forest (média e desvio entre árvores) | [🖼️ Abrir imagem](./fig_09_01_random_forest_importancia.png) |
| 12 | **Figura 10.1** | [Questão 10](../questoes/questao_10/README.md) | SVM linear × kernel RBF em dados sintéticos em formato de luas | [🖼️ Abrir imagem](./fig_10_01_svm_linear_vs_rbf_luas.png) |
| 13 | **Figura 11.1** | [Questão 11](../questoes/questao_11/README.md) | Matriz de confusão da Regressão Logística na validação | [🖼️ Abrir imagem](./fig_11_01_matriz_confusao_validacao.png) |
| 14 | **Figura 11.2** | [Questão 11](../questoes/questao_11/README.md) | Curvas ROC e Precisão × Recall (virginica contra o resto) | [🖼️ Abrir imagem](./fig_11_02_curvas_roc_precisao_recall.png) |
| 15 | **Figura 12.1** | [Questão 12](../questoes/questao_12/README.md) | Instabilidade da acurácia do k-NN em 100 divisões treino/validação | [🖼️ Abrir imagem](./fig_12_01_instabilidade_100_divisoes.png) |
| 16 | **Figura 12.2** | [Questão 12](../questoes/questao_12/README.md) | Variação da acurácia entre as 5 dobras da validação cruzada | [🖼️ Abrir imagem](./fig_12_02_validacao_cruzada_5_dobras.png) |
| 17 | **Figura 13.1** | [Questão 13](../questoes/questao_13/README.md) | Curva de validação e curvas de aprendizado (diagnóstico de overfitting) | [🖼️ Abrir imagem](./fig_13_01_overfitting_curvas_aprendizado.png) |
| 18 | **Figura 13.2** | [Questão 13](../questoes/questao_13/README.md) | Desempenho final no conjunto de TESTE (classificação e regressão) | [🖼️ Abrir imagem](./fig_13_02_desempenho_final_teste.png) |
| 19 | **Figura 14.1** | [Questão 14](../questoes/questao_14/README.md) | K-Means em ação: evolução dos centroides e grupos por iteração | [🖼️ Abrir imagem](./fig_14_01_kmeans_iteracoes.png) |
| 20 | **Figura 15.1** | [Questão 15](../questoes/questao_15/README.md) | Indicadores para escolha de k no K-Means (Inércia, Silhueta, CH, DB) | [🖼️ Abrir imagem](./fig_15_01_kmeans_indicadores_k.png) |
| 21 | **Figura 15.2** | [Questão 15](../questoes/questao_15/README.md) | Grupos descobertos pelo K-Means (k = 3) ao lado das espécies reais | [🖼️ Abrir imagem](./fig_15_02_kmeans_grupos_vs_especies.png) |
| 22 | **Figura 15.3** | [Questão 15](../questoes/questao_15/README.md) | Gráfico de silhueta individual de cada flor (k = 3) | [🖼️ Abrir imagem](./fig_15_03_kmeans_silhueta_flores.png) |
| 23 | **Figura 16.1** | [Questão 16](../questoes/questao_16/README.md) | Dendrograma do agrupamento hierárquico (ligação ward) | [🖼️ Abrir imagem](./fig_16_01_hierarquico_dendrograma.png) |
| 24 | **Figura 16.2** | [Questão 16](../questoes/questao_16/README.md) | Distância ao 5º vizinho para escolha do parâmetro eps no DBSCAN | [🖼️ Abrir imagem](./fig_16_02_dbscan_joelho_eps.png) |
| 25 | **Figura 16.3** | [Questão 16](../questoes/questao_16/README.md) | K-Means × Hierárquico (single) × DBSCAN em conjuntos sintéticos | [🖼️ Abrir imagem](./fig_16_03_comparacao_sinteticos.png) |
| 26 | **Figura 16.4** | [Questão 16](../questoes/questao_16/README.md) | Comparação dos três métodos de agrupamento no plano das pétalas | [🖼️ Abrir imagem](./fig_16_04_comparacao_metodos_iris.png) |
| 27 | **Figura 17.1** | [Questão 17](../questoes/questao_17/README.md) | PCA: gráfico de declive (scree plot) da variância explicada | [🖼️ Abrir imagem](./fig_17_01_pca_scree_plot.png) |
| 28 | **Figura 17.2** | [Questão 17](../questoes/questao_17/README.md) | Projeção das 150 flores nos dois primeiros componentes principais (PC1 × PC2) | [🖼️ Abrir imagem](./fig_17_02_pca_projecao_2d.png) |
| 29 | **Figura 17.3** | [Questão 17](../questoes/questao_17/README.md) | Projeção t-SNE nas 150 flores para perplexity 5, 20 e 40 | [🖼️ Abrir imagem](./fig_17_03_tsne_perplexity.png) |
| 30 | **Figura 17.4** | [Questão 17](../questoes/questao_17/README.md) | Maldição da dimensionalidade: razão entre distâncias em alta dimensão | [🖼️ Abrir imagem](./fig_17_04_maldicao_dimensionalidade.png) |
| 31 | **Figura 18.1** | [Questão 18](../questoes/questao_18/README.md) | Importância das medidas por três métodos (Logística, Floresta e Permutação) | [🖼️ Abrir imagem](./fig_18_01_interpretabilidade_importancias.png) |
| 32 | **Figura 18.2** | [Questão 18](../questoes/questao_18/README.md) | Gráficos de Dependência Parcial (PDP) para a classe virginica | [🖼️ Abrir imagem](./fig_18_02_dependencia_parcial_pdp.png) |
| 33 | **Figura 19.1** | [Questão 19](../questoes/questao_19/README.md) | Confiança do modelo (maior probabilidade) × taxa de acerto | [🖼️ Abrir imagem](./fig_19_01_confianca_vs_acerto.png) |

---

## 🖼️ Visualização Prévia Completa

### Figura 3.1 — Distribuição das quatro medidas (histogramas e boxplots por espécie)
- **Questão associada:** [Questão 03 — Aula 3](../questoes/questao_03/README.md)
- **Arquivo:** [`fig_03_01_distribuicao_medidas.png`](./fig_03_01_distribuicao_medidas.png)

![Figura 3.1 - Distribuição das quatro medidas (histogramas e boxplots por espécie)](./fig_03_01_distribuicao_medidas.png)

---

### Figura 3.2 — Dispersão entre pares de medidas, colorida pela espécie
- **Questão associada:** [Questão 03 — Aula 3](../questoes/questao_03/README.md)
- **Arquivo:** [`fig_03_02_dispersao_pares.png`](./fig_03_02_dispersao_pares.png)

![Figura 3.2 - Dispersão entre pares de medidas, colorida pela espécie](./fig_03_02_dispersao_pares.png)

---

### Figura 3.3 — Matriz de correlação entre as medidas (base toda vs. só setosa)
- **Questão associada:** [Questão 03 — Aula 3](../questoes/questao_03/README.md)
- **Arquivo:** [`fig_03_03_correlacao_medidas.png`](./fig_03_03_correlacao_medidas.png)

![Figura 3.3 - Matriz de correlação entre as medidas (base toda vs. só setosa)](./fig_03_03_correlacao_medidas.png)

---

### Figura 4.1 — Boxplots da base original destacando candidatos a outlier (IQR)
- **Questão associada:** [Questão 04 — Aula 4](../questoes/questao_04/README.md)
- **Arquivo:** [`fig_04_01_boxplots_outliers_iqr.png`](./fig_04_01_boxplots_outliers_iqr.png)

![Figura 4.1 - Boxplots da base original destacando candidatos a outlier (IQR)](./fig_04_01_boxplots_outliers_iqr.png)

---

### Figura 5.1 — As quatro medidas antes e depois do escalonamento
- **Questão associada:** [Questão 05 — Aula 5](../questoes/questao_05/README.md)
- **Arquivo:** [`fig_05_01_escalonamento_medidas.png`](./fig_05_01_escalonamento_medidas.png)

![Figura 5.1 - As quatro medidas antes e depois do escalonamento](./fig_05_01_escalonamento_medidas.png)

---

### Figura 6.1 — Diagnóstico da Regressão Linear (modelo 3): previsto × real e resíduos
- **Questão associada:** [Questão 06 — Aula 6](../questoes/questao_06/README.md)
- **Arquivo:** [`fig_06_01_diagnostico_regressao_linear.png`](./fig_06_01_diagnostico_regressao_linear.png)

![Figura 6.1 - Diagnóstico da Regressão Linear (modelo 3): previsto × real e resíduos](./fig_06_01_diagnostico_regressao_linear.png)

---

### Figura 7.1 — Função sigmoide e fronteira de decisão da Regressão Logística
- **Questão associada:** [Questão 07 — Aula 7](../questoes/questao_07/README.md)
- **Arquivo:** [`fig_07_01_sigmoide_fronteira_logistica.png`](./fig_07_01_sigmoide_fronteira_logistica.png)

![Figura 7.1 - Função sigmoide e fronteira de decisão da Regressão Logística](./fig_07_01_sigmoide_fronteira_logistica.png)

---

### Figura 8.1 — k-NN: acurácia no treino e na validação em função de k
- **Questão associada:** [Questão 08 — Aula 8](../questoes/questao_08/README.md)
- **Arquivo:** [`fig_08_01_knn_varredura_k.png`](./fig_08_01_knn_varredura_k.png)

![Figura 8.1 - k-NN: acurácia no treino e na validação em função de k](./fig_08_01_knn_varredura_k.png)

---

### Figura 8.2 — Árvore de Decisão: acurácia no treino e na validação por profundidade
- **Questão associada:** [Questão 08 — Aula 8](../questoes/questao_08/README.md)
- **Arquivo:** [`fig_08_02_arvore_profundidade.png`](./fig_08_02_arvore_profundidade.png)

![Figura 8.2 - Árvore de Decisão: acurácia no treino e na validação por profundidade](./fig_08_02_arvore_profundidade.png)

---

### Figura 8.3 — Árvore de Decisão escolhida (regras, Gini e classes)
- **Questão associada:** [Questão 08 — Aula 8](../questoes/questao_08/README.md)
- **Arquivo:** [`fig_08_03_arvore_decisao.png`](./fig_08_03_arvore_decisao.png)

![Figura 8.3 - Árvore de Decisão escolhida (regras, Gini e classes)](./fig_08_03_arvore_decisao.png)

---

### Figura 9.1 — Importância das medidas na Random Forest (média e desvio entre árvores)
- **Questão associada:** [Questão 09 — Aula 9](../questoes/questao_09/README.md)
- **Arquivo:** [`fig_09_01_random_forest_importancia.png`](./fig_09_01_random_forest_importancia.png)

![Figura 9.1 - Importância das medidas na Random Forest (média e desvio entre árvores)](./fig_09_01_random_forest_importancia.png)

---

### Figura 10.1 — SVM linear × kernel RBF em dados sintéticos em formato de luas
- **Questão associada:** [Questão 10 — Aula 10](../questoes/questao_10/README.md)
- **Arquivo:** [`fig_10_01_svm_linear_vs_rbf_luas.png`](./fig_10_01_svm_linear_vs_rbf_luas.png)

![Figura 10.1 - SVM linear × kernel RBF em dados sintéticos em formato de luas](./fig_10_01_svm_linear_vs_rbf_luas.png)

---

### Figura 11.1 — Matriz de confusão da Regressão Logística na validação
- **Questão associada:** [Questão 11 — Aula 11](../questoes/questao_11/README.md)
- **Arquivo:** [`fig_11_01_matriz_confusao_validacao.png`](./fig_11_01_matriz_confusao_validacao.png)

![Figura 11.1 - Matriz de confusão da Regressão Logística na validação](./fig_11_01_matriz_confusao_validacao.png)

---

### Figura 11.2 — Curvas ROC e Precisão × Recall (virginica contra o resto)
- **Questão associada:** [Questão 11 — Aula 11](../questoes/questao_11/README.md)
- **Arquivo:** [`fig_11_02_curvas_roc_precisao_recall.png`](./fig_11_02_curvas_roc_precisao_recall.png)

![Figura 11.2 - Curvas ROC e Precisão × Recall (virginica contra o resto)](./fig_11_02_curvas_roc_precisao_recall.png)

---

### Figura 12.1 — Instabilidade da acurácia do k-NN em 100 divisões treino/validação
- **Questão associada:** [Questão 12 — Aula 12](../questoes/questao_12/README.md)
- **Arquivo:** [`fig_12_01_instabilidade_100_divisoes.png`](./fig_12_01_instabilidade_100_divisoes.png)

![Figura 12.1 - Instabilidade da acurácia do k-NN em 100 divisões treino/validação](./fig_12_01_instabilidade_100_divisoes.png)

---

### Figura 12.2 — Variação da acurácia entre as 5 dobras da validação cruzada
- **Questão associada:** [Questão 12 — Aula 12](../questoes/questao_12/README.md)
- **Arquivo:** [`fig_12_02_validacao_cruzada_5_dobras.png`](./fig_12_02_validacao_cruzada_5_dobras.png)

![Figura 12.2 - Variação da acurácia entre as 5 dobras da validação cruzada](./fig_12_02_validacao_cruzada_5_dobras.png)

---

### Figura 13.1 — Curva de validação e curvas de aprendizado (diagnóstico de overfitting)
- **Questão associada:** [Questão 13 — Aula 13](../questoes/questao_13/README.md)
- **Arquivo:** [`fig_13_01_overfitting_curvas_aprendizado.png`](./fig_13_01_overfitting_curvas_aprendizado.png)

![Figura 13.1 - Curva de validação e curvas de aprendizado (diagnóstico de overfitting)](./fig_13_01_overfitting_curvas_aprendizado.png)

---

### Figura 13.2 — Desempenho final no conjunto de TESTE (classificação e regressão)
- **Questão associada:** [Questão 13 — Aula 13](../questoes/questao_13/README.md)
- **Arquivo:** [`fig_13_02_desempenho_final_teste.png`](./fig_13_02_desempenho_final_teste.png)

![Figura 13.2 - Desempenho final no conjunto de TESTE (classificação e regressão)](./fig_13_02_desempenho_final_teste.png)

---

### Figura 14.1 — K-Means em ação: evolução dos centroides e grupos por iteração
- **Questão associada:** [Questão 14 — Aula 14](../questoes/questao_14/README.md)
- **Arquivo:** [`fig_14_01_kmeans_iteracoes.png`](./fig_14_01_kmeans_iteracoes.png)

![Figura 14.1 - K-Means em ação: evolução dos centroides e grupos por iteração](./fig_14_01_kmeans_iteracoes.png)

---

### Figura 15.1 — Indicadores para escolha de k no K-Means (Inércia, Silhueta, CH, DB)
- **Questão associada:** [Questão 15 — Aula 15](../questoes/questao_15/README.md)
- **Arquivo:** [`fig_15_01_kmeans_indicadores_k.png`](./fig_15_01_kmeans_indicadores_k.png)

![Figura 15.1 - Indicadores para escolha de k no K-Means (Inércia, Silhueta, CH, DB)](./fig_15_01_kmeans_indicadores_k.png)

---

### Figura 15.2 — Grupos descobertos pelo K-Means (k = 3) ao lado das espécies reais
- **Questão associada:** [Questão 15 — Aula 15](../questoes/questao_15/README.md)
- **Arquivo:** [`fig_15_02_kmeans_grupos_vs_especies.png`](./fig_15_02_kmeans_grupos_vs_especies.png)

![Figura 15.2 - Grupos descobertos pelo K-Means (k = 3) ao lado das espécies reais](./fig_15_02_kmeans_grupos_vs_especies.png)

---

### Figura 15.3 — Gráfico de silhueta individual de cada flor (k = 3)
- **Questão associada:** [Questão 15 — Aula 15](../questoes/questao_15/README.md)
- **Arquivo:** [`fig_15_03_kmeans_silhueta_flores.png`](./fig_15_03_kmeans_silhueta_flores.png)

![Figura 15.3 - Gráfico de silhueta individual de cada flor (k = 3)](./fig_15_03_kmeans_silhueta_flores.png)

---

### Figura 16.1 — Dendrograma do agrupamento hierárquico (ligação ward)
- **Questão associada:** [Questão 16 — Aula 16](../questoes/questao_16/README.md)
- **Arquivo:** [`fig_16_01_hierarquico_dendrograma.png`](./fig_16_01_hierarquico_dendrograma.png)

![Figura 16.1 - Dendrograma do agrupamento hierárquico (ligação ward)](./fig_16_01_hierarquico_dendrograma.png)

---

### Figura 16.2 — Distância ao 5º vizinho para escolha do parâmetro eps no DBSCAN
- **Questão associada:** [Questão 16 — Aula 16](../questoes/questao_16/README.md)
- **Arquivo:** [`fig_16_02_dbscan_joelho_eps.png`](./fig_16_02_dbscan_joelho_eps.png)

![Figura 16.2 - Distância ao 5º vizinho para escolha do parâmetro eps no DBSCAN](./fig_16_02_dbscan_joelho_eps.png)

---

### Figura 16.3 — K-Means × Hierárquico (single) × DBSCAN em conjuntos sintéticos
- **Questão associada:** [Questão 16 — Aula 16](../questoes/questao_16/README.md)
- **Arquivo:** [`fig_16_03_comparacao_sinteticos.png`](./fig_16_03_comparacao_sinteticos.png)

![Figura 16.3 - K-Means × Hierárquico (single) × DBSCAN em conjuntos sintéticos](./fig_16_03_comparacao_sinteticos.png)

---

### Figura 16.4 — Comparação dos três métodos de agrupamento no plano das pétalas
- **Questão associada:** [Questão 16 — Aula 16](../questoes/questao_16/README.md)
- **Arquivo:** [`fig_16_04_comparacao_metodos_iris.png`](./fig_16_04_comparacao_metodos_iris.png)

![Figura 16.4 - Comparação dos três métodos de agrupamento no plano das pétalas](./fig_16_04_comparacao_metodos_iris.png)

---

### Figura 17.1 — PCA: gráfico de declive (scree plot) da variância explicada
- **Questão associada:** [Questão 17 — Aula 17](../questoes/questao_17/README.md)
- **Arquivo:** [`fig_17_01_pca_scree_plot.png`](./fig_17_01_pca_scree_plot.png)

![Figura 17.1 - PCA: gráfico de declive (scree plot) da variância explicada](./fig_17_01_pca_scree_plot.png)

---

### Figura 17.2 — Projeção das 150 flores nos dois primeiros componentes principais (PC1 × PC2)
- **Questão associada:** [Questão 17 — Aula 17](../questoes/questao_17/README.md)
- **Arquivo:** [`fig_17_02_pca_projecao_2d.png`](./fig_17_02_pca_projecao_2d.png)

![Figura 17.2 - Projeção das 150 flores nos dois primeiros componentes principais (PC1 × PC2)](./fig_17_02_pca_projecao_2d.png)

---

### Figura 17.3 — Projeção t-SNE nas 150 flores para perplexity 5, 20 e 40
- **Questão associada:** [Questão 17 — Aula 17](../questoes/questao_17/README.md)
- **Arquivo:** [`fig_17_03_tsne_perplexity.png`](./fig_17_03_tsne_perplexity.png)

![Figura 17.3 - Projeção t-SNE nas 150 flores para perplexity 5, 20 e 40](./fig_17_03_tsne_perplexity.png)

---

### Figura 17.4 — Maldição da dimensionalidade: razão entre distâncias em alta dimensão
- **Questão associada:** [Questão 17 — Aula 17](../questoes/questao_17/README.md)
- **Arquivo:** [`fig_17_04_maldicao_dimensionalidade.png`](./fig_17_04_maldicao_dimensionalidade.png)

![Figura 17.4 - Maldição da dimensionalidade: razão entre distâncias em alta dimensão](./fig_17_04_maldicao_dimensionalidade.png)

---

### Figura 18.1 — Importância das medidas por três métodos (Logística, Floresta e Permutação)
- **Questão associada:** [Questão 18 — Aula 18](../questoes/questao_18/README.md)
- **Arquivo:** [`fig_18_01_interpretabilidade_importancias.png`](./fig_18_01_interpretabilidade_importancias.png)

![Figura 18.1 - Importância das medidas por três métodos (Logística, Floresta e Permutação)](./fig_18_01_interpretabilidade_importancias.png)

---

### Figura 18.2 — Gráficos de Dependência Parcial (PDP) para a classe virginica
- **Questão associada:** [Questão 18 — Aula 18](../questoes/questao_18/README.md)
- **Arquivo:** [`fig_18_02_dependencia_parcial_pdp.png`](./fig_18_02_dependencia_parcial_pdp.png)

![Figura 18.2 - Gráficos de Dependência Parcial (PDP) para a classe virginica](./fig_18_02_dependencia_parcial_pdp.png)

---

### Figura 19.1 — Confiança do modelo (maior probabilidade) × taxa de acerto
- **Questão associada:** [Questão 19 — Aula 19](../questoes/questao_19/README.md)
- **Arquivo:** [`fig_19_01_confianca_vs_acerto.png`](./fig_19_01_confianca_vs_acerto.png)

![Figura 19.1 - Confiança do modelo (maior probabilidade) × taxa de acerto](./fig_19_01_confianca_vs_acerto.png)

---


[⬆️ Voltar ao topo](#-galeria-de-gráficos-enumerados-de-figura-31-a-figura-191) | [🏠 Voltar ao README Principal](../README.md)
