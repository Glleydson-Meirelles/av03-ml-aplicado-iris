[⬅️ Questão 10](../questao_10/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 12](../questao_12/README.md)

---

# 📝 Questão 11 — Aula 11 — Métricas de classificação: matriz de confusão, AUC e custo

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Avaliação, validação cruzada e laboratório |
| **Referência no Notebook** | Células 11.1 a 11.4; Tabelas 11.1 a 11.7; Figuras 11.1 e 11.2 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Aprofunda-se a avaliação de classificadores: extração manual de VP, FN, FP e VN da matriz de confusão 3×3, cálculo de precisão, recall, F1, médias macro e ponderada, curvas ROC e Precisão×Recall (AUC OvR) para todos os 6 modelos candidatos e escolha de limiar guiada por matriz de custos hipotéticos (FN = 5, FP = 1).

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Classe real \ Previsto | setosa | versicolor | virginica |
|---|---:|---:|---:|
| **setosa** | 10 | 0 | 0 |
| **versicolor** | 0 | 9 | 1 |
| **virginica** | 0 | 1 | 9 |

---

## ✅ Questão e Respostas

### a) VP, FN, FP, VN e métricas para a classe `versicolor` (3 pontos)

- **Contagens:** $\text{VP} = 9$, $\text{FN} = 1$, $\text{FP} = 1$, $\text{VN} = 19$.
- **Precisão:** $\frac{9}{9 + 1} = \mathbf{0,900}$
- **Recall:** $\frac{9}{9 + 1} = \mathbf{0,900}$
- **F1:** $\frac{2 \times 0,900 \times 0,900}{0,900 + 0,900} = \mathbf{0,900}$

### b) Acurácia global e diferença entre média macro e ponderada (2 pontos)

- **Acurácia global:** $\frac{10 + 9 + 9}{30} = \frac{28}{30} \approx \mathbf{0,933}$ ($93,3\%$). 
- **Macro vs. Ponderada:** a média **macro** dá o mesmo peso a todas as classes (média simples); a média **ponderada** pondera cada classe pelo número de amostras reais que ela possui.

### c) O que a AUC mede e por que independe de limiar (2 pontos)

A **AUC** (área sob a curva ROC) mede a capacidade do modelo de ordenar/ranquear exemplos positivos acima dos negativos (de `0,5` ao acaso a `1,0` perfeito). Ela não depende de um limiar fixo porque avalia o desempenho ao longo de todos os limiares possíveis entre `0` e `1`.

### d) Custo total nos limiares 0,50 e 0,70 e limiar teórico (3 pontos)

- **Limiar 0,50 (2 FN, 1 FP):** $(2 \times 5) + (1 \times 1) = \mathbf{11}$
- **Limiar 0,70 (6 FN, 0 FP):** $(6 \times 5) + (0 \times 1) = \mathbf{30}$
- **Limiar teórico:** $\frac{\text{FP}}{\text{FP} + \text{FN}} = \frac{1}{1 + 5} = \frac{1}{6} \approx \mathbf{0,167}$

---

## 📈 Gráficos desta Questão

### Figura 11.1 — Matriz de confusão da Regressão Logística (validação)

![Figura 11.1 — Matriz de confusão da Regressão Logística (validação)](../../graficos/fig_11_01_matriz_confusao_validacao.png)

🔗 [Abrir imagem em tela cheia (`fig_11_01_matriz_confusao_validacao.png`)](../../graficos/fig_11_01_matriz_confusao_validacao.png)

### Figura 11.2 — Curvas ROC e Precisão × Recall (virginica contra o resto)

![Figura 11.2 — Curvas ROC e Precisão × Recall (virginica contra o resto)](../../graficos/fig_11_02_curvas_roc_precisao_recall.png)

🔗 [Abrir imagem em tela cheia (`fig_11_02_curvas_roc_precisao_recall.png`)](../../graficos/fig_11_02_curvas_roc_precisao_recall.png)


---

[⬅️ Questão 10](../questao_10/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 12](../questao_12/README.md)
