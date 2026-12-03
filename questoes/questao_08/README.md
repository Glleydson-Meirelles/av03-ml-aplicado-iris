[⬅️ Questão 07](../questao_07/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 09](../questao_09/README.md)

---

# 📝 Questão 08 — Aula 8 — k-NN e Árvore de Decisão

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Modelos supervisionados |
| **Referência no Notebook** | Células 8.1 a 8.3; Tabelas 8.1 a 8.5; Figuras 8.1 a 8.3 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Comparam-se dois modelos não paramétricos: o **k-NN** (varrendo valores ímpares de $k$ de 1 a 25 e escolhendo $k = 15$, o maior entre os empatados na validação) e a **Árvore de Decisão** (varrendo profundidade de 1 a 8 e escolhendo profundidade 4, a menor entre as empatadas). Calcula-se o índice de impureza de Gini manualmente e analisam-se as regras legíveis e importâncias das medidas.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| k | Acurácia treino | Acurácia validação |
|---:|---:|---:|
| 1 | 1,000 | 0,900 |
| 15 | 0,967 | 0,967 |
| 25 | 0,922 | 0,900 |

Regras da árvore (prof. 4): `comp_petala <= 2,45` → *setosa*; senão `larg_petala > 1,65` → *virginica*; senão `comp_petala <= 5,00` → *versicolor*; senão `comp_sepala <= 6,15` → *versicolor*, caso contrário *virginica*.

---

## ✅ Questão e Respostas

### a) k = 1 no treino/validação e exigência de padronização (3 pontos)

- Com $k = 1$, cada flor do treino é seu próprio vizinho mais próximo, acertando `1,000` no treino mas decorando ruído (*overfitting*), caindo para `0,900` na validação.
- O **k-NN** exige padronização porque usa distâncias geométricas (variáveis com maior escala dominariam o cálculo). A **árvore** faz cortes independentes por limiar em cada variável, sendo invariante à escala.

### b) Cálculo do Gini da raiz, filhos e ponderado (3 pontos)

- **Raiz (30/30/30):** $G_{\text{raiz}} = 1 - 3 \times (1/3)^2 = 1 - 3/9 = \mathbf{0,667}$
- **Filho esquerdo (30 setosa):** $G_{\text{esq}} = 1 - (30/30)^2 = \mathbf{0,000}$
- **Filho direito (30 versicolor, 30 virginica):** $G_{\text{dir}} = 1 - 2 \times (1/2)^2 = \mathbf{0,500}$
- **Gini ponderado:** $G_{\text{pond}} = \frac{30 \times 0 + 60 \times 0,500}{90} = \mathbf{0,333}$

### c) Classificação das flores (X), (Y) e (Z) pelas regras (2 pontos)

- **(X)** `comp_petala=4,0; larg_petala=1,3; comp_sepala=5,6`: $4,0 > 2,45$; $1,3 \le 1,65$; $4,0 \le 5,00$ → **versicolor**
- **(Y)** `comp_petala=5,2; larg_petala=1,5; comp_sepala=6,5`: $5,2 > 2,45$; $1,5 \le 1,65$; $5,2 > 5,00$; $6,5 > 6,15$ → **virginica**
- **(Z)** `comp_petala=5,0; larg_petala=1,9; comp_sepala=6,0`: $5,0 > 2,45$; $1,9 > 1,65$ → **virginica**

### d) Interpretação das importâncias da árvore (2 pontos)

A árvore apoia **98,4%** da sua decisão nas medidas da pétala (`comp_petala` = `0,516` + `larg_petala` = `0,468`), usa muito pouco `comp_sepala` (`0,017`) e descarta totalmente `larg_sepala` (`0,000`), coerente com a EDA.

---

## 📈 Gráficos desta Questão

### Figura 8.1 — k-NN: acurácia de treino e validação em função de k

![Figura 8.1 — k-NN: acurácia de treino e validação em função de k](../../graficos/fig_08_01_knn_varredura_k.png)

🔗 [Abrir imagem em tela cheia (`fig_08_01_knn_varredura_k.png`)](../../graficos/fig_08_01_knn_varredura_k.png)

### Figura 8.2 — Árvore de Decisão: treino × validação por profundidade máxima

![Figura 8.2 — Árvore de Decisão: treino × validação por profundidade máxima](../../graficos/fig_08_02_arvore_profundidade.png)

🔗 [Abrir imagem em tela cheia (`fig_08_02_arvore_profundidade.png`)](../../graficos/fig_08_02_arvore_profundidade.png)

### Figura 8.3 — Árvore de Decisão escolhida (regras, Gini e classes)

![Figura 8.3 — Árvore de Decisão escolhida (regras, Gini e classes)](../../graficos/fig_08_03_arvore_decisao.png)

🔗 [Abrir imagem em tela cheia (`fig_08_03_arvore_decisao.png`)](../../graficos/fig_08_03_arvore_decisao.png)


---

[⬅️ Questão 07](../questao_07/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 09](../questao_09/README.md)
