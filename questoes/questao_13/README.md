[⬅️ Questão 12](../questao_12/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 14](../questao_14/README.md)

---

# 📝 Questão 13 — Aula 13 — Overfitting, regularização, laboratório e teste final

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Avaliação, validação cruzada e laboratório |
| **Referência no Notebook** | Células 13.1 a 13.6; Tabelas 13.1 a 13.12; Figuras 13.1 e 13.2 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Diagnostica-se *underfitting* e *overfitting* com curvas de validação e aprendizado (usando só sépalas), compara-se Ridge (L2) e Lasso (L1) com 20 colunas de ruído artificiais, executa-se o `GridSearchCV` na SVM, realiza-se o **Laboratório de Comparação (CV repetida 5×3)** para escolher o modelo final pela regra da simplicidade (Regressão Logística e Regressão Linear) e **abre-se o conjunto de TESTE uma única vez**.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Situação | Treino | Validação | Observação |
|---|---:|---:|---|
| Árvore, profundidade 1 | 0,633 | 0,617 | erra até no treino |
| Árvore, profundidade 6 | 0,890 | 0,725 | gap 0,165 |
| Regressão linear ($R^2$, 23 coef.) | 0,984 | 0,941 | ruído incluído |
| Ridge $\alpha = 10$ ($R^2$) | 0,968 | 0,888 | 23 coef. $\ne 0$ |
| Lasso $\alpha = 0,05$ ($R^2$) | 0,975 | 0,962 | 9 coef. $\ne 0$ |

CV repetida (5×3): SVM `0,972 ± 0,026`; Random Forest `0,961 ± 0,033`; Regressão Logística `0,958 ± 0,031` (complexidade 1). Teste final: acurácia `0,933` (IC 95%: `0,83` a `1,00`).

---

## ✅ Questão e Respostas

### a) Diagnóstico e distância treino − validação (2 pontos)

- **Profundidade 1:** ***underfitting*** (erra até no treino). Distância: $0,633 - 0,617 = \mathbf{0,016}$.
- **Profundidade 6:** ***overfitting*** (decora o treino e cai na validação). Distância: $0,890 - 0,725 = \mathbf{0,165}$.

### b) Por que o Lasso venceu no experimento com ruído e o cenário real (3 pontos)

O **Lasso (L1)** zerou coeficientes de colunas irrelevantes (reduziu de 23 para 9 coeficientes $\ne 0$), eliminando o ruído; já o Ridge ($\alpha = 10$) encolheu inclusive os coeficientes úteis. No projeto real há poucas variáveis e todas são informativas, logo o Lasso não supera a regressão linear simples.

### c) Escolha da Regressão Logística pela regra "dentro de 1 desvio" (3 pontos)

Limite mínimo a partir do melhor modelo (SVM): $0,972 - 0,026 = \mathbf{0,946}$. Como a **Regressão Logística** obteve $0,958 \ge 0,946$, ela empata estatisticamente dentro de 1 desvio-padrão e é escolhida por ser o modelo de **menor complexidade (nível 1)**.

### d) Margem da meta no teste e por que abrir o teste apenas uma vez (2 pontos)

- **Margem:** meta ($\ge 0,93$) atingida por apenas **$0,003$** ($0,933 - 0,930$).
- **Abrir uma única vez:** voltar atrás para ajustar o modelo olhando o teste o transformaria em conjunto de validação, invalidando a estimativa imparcial de generalização.

---

## 📈 Gráficos desta Questão

### Figura 13.1 — Curva de validação e curvas de aprendizado (diagnóstico de overfitting)

![Figura 13.1 — Curva de validação e curvas de aprendizado (diagnóstico de overfitting)](../../graficos/fig_13_01_overfitting_curvas_aprendizado.png)

🔗 [Abrir imagem em tela cheia (`fig_13_01_overfitting_curvas_aprendizado.png`)](../../graficos/fig_13_01_overfitting_curvas_aprendizado.png)

### Figura 13.2 — Desempenho final no conjunto de TESTE (classificação e regressão)

![Figura 13.2 — Desempenho final no conjunto de TESTE (classificação e regressão)](../../graficos/fig_13_02_desempenho_final_teste.png)

🔗 [Abrir imagem em tela cheia (`fig_13_02_desempenho_final_teste.png`)](../../graficos/fig_13_02_desempenho_final_teste.png)


---

[⬅️ Questão 12](../questao_12/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 14](../questao_14/README.md)
