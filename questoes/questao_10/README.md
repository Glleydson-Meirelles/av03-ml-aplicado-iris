[⬅️ Questão 09](../questao_09/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 11](../questao_11/README.md)

---

# 📝 Questão 10 — Aula 10 — SVM, kernels, parâmetro C e prova prática simulada (Wine)

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Modelos supervisionados |
| **Referência no Notebook** | Células 10.1 a 10.3; Tabelas 10.1 a 10.4; Figura 10.1 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Demonstra-se o poder dos *kernels* da SVM em dados sintéticos em formato de luas (linear `0,856` vs. RBF `0,933`), faz-se a varredura de `kernel` e `C` na base Iris e executa-se uma **prova prática simulada** completa em uma base nova (**Wine**, 178 vinhos, 13 medidas), percorrendo todo o fluxo profissional de divisão, *baseline*, *pipelines*, seleção na validação e abertura única do teste.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Kernel | C | Acurácia treino | Acurácia validação | Vetores de suporte |
|---|---:|---:|---:|---:|
| poly | 0,1 | 0,833 | 0,800 | 66 |
| poly | 10 | 0,989 | 0,967 | 20 |
| poly | 100 | 0,989 | 0,967 | 12 |
| linear | 100 | 0,989 | 0,900 | 10 |

---

## ✅ Questão e Respostas

### a) O que o parâmetro C controla (ilustrado nas linhas poly) (2 pontos)

O parâmetro **$C$** controla a penalidade sobre erros no treino: $C$ pequeno cria margem mais larga e modelo mais simples; $C$ grande força ajuste mais fiel ao treino. Nas linhas `poly`: com $C = 0,1$, há **66 vetores de suporte** e acurácia `0,800` na validação; com $C = 10$ e $C = 100$, reduz-se para **20** e **12 vetores de suporte**, subindo a validação para `0,967`.

### b) Kernel RBF nas luas × base Iris (2 pontos)

As luas não são separáveis por uma reta, então o kernel RBF cria fronteiras curvas (`0,933` vs. `0,856`). Porém, esses dados são sintéticos; na base Iris, as espécies já são quase linearmente separáveis e pequenas diferenças entre kernels na validação não são conclusivas.

### c) Por que diferenças na validação não são conclusivas e o que usar (3 pontos)

A validação possui apenas **30 flores**: 1 única flor muda a acurácia em **3,3 pontos percentuais** (a diferença entre `0,967` e `0,933` é de apenas 1 flor). No lugar de uma única divisão, deve-se usar **validação cruzada**.

### d) Passos da prova prática simulada (Wine) e confiabilidade (3 pontos)

1. Divisão estratificada em treino, validação e teste (60% / 20% / 20%).
2. Cálculo do *baseline* (`0,389`).
3. Montagem de *pipelines* com escalonamento interno.
4. Comparação dos modelos na validação.
5. Escolha do modelo (Regressão Logística) e reajuste com treino + validação.
6. Abertura única do conjunto de teste (`0,972`).

**Confiabilidade:** garantida porque o teste permaneceu isolado do início ao fim e o pré-processamento foi ajustado exclusivamente no treino.

---

## 📈 Gráficos desta Questão

### Figura 10.1 — SVM linear × kernel RBF em dados sintéticos em formato de luas

![Figura 10.1 — SVM linear × kernel RBF em dados sintéticos em formato de luas](../../graficos/fig_10_01_svm_linear_vs_rbf_luas.png)

🔗 [Abrir imagem em tela cheia (`fig_10_01_svm_linear_vs_rbf_luas.png`)](../../graficos/fig_10_01_svm_linear_vs_rbf_luas.png)


---

[⬅️ Questão 09](../questao_09/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 11](../questao_11/README.md)
