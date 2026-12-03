[⬅️ Questão 01](../questao_01/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 03](../questao_03/README.md)

---

# 📝 Questão 02 — Aula 2 — Canvas de projeto, vazamento de dados e critérios de sucesso

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Fundamentos, Canvas, dados e EDA |
| **Referência no Notebook** | Células 2.1 a 2.4; Tabelas 2.1 a 2.5 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Aqui definimos o **Canvas de Projeto de ML** antes de treinar qualquer modelo: o problema de negócio, as decisões apoiadas, os alvos (`especie` e `comp_petala`), os *baselines* e as metas quantitativas. Também simulamos um vazamento real com a coluna artificial `codigo_etiqueta` (criada apenas depois de um botânico identificar a flor), mostrando como ela infla artificialmente a acurácia de `0,767` para `0,980`.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Features usadas | Acurácia (validação cruzada) | Funcionaria no campo? |
|---|---:|:---:|
| 2 medidas de sépala (legítimas) | 0,767 | Sim |
| 2 medidas + `codigo_etiqueta` (vazamento) | 0,980 | **Não** |

Metas no teste (30 flores, 10 por espécie): Acurácia $\ge 0,93$, menor recall por espécie $\ge 0,90$ e $R^2 \ge 0,90$. Baseline de classificação: `0,333`.

---

## ✅ Questão e Respostas

### a) Por que o modelo com `codigo_etiqueta` não serve e pergunta de verificação (3 pontos)

Porque sofre de **vazamento de dados (*data leakage*)**: o código só é impresso após a identificação pelo botânico, não existindo no momento da previsão em campo. A pergunta de verificação sugerida pelo notebook é: **"Essa informação existe no momento da previsão?"**

### b) Identificação de vazamento entre colunas candidatas (2 pontos)

- **(A) `larg_petala`:** Não é vazamento — medida legítima obtida em campo antes da previsão.
- **(B) `especie_confirmada_pelo_botanico`:** **É vazamento** — carrega a própria resposta/alvo que só existe após a identificação.
- **(C) `comp_sepala`:** Não é vazamento — medida legítima feita em campo.

### c) Número máximo de erros permitido no teste (3 pontos)

- **Para acurácia $\ge 0,93$ em 30 flores:** máximo de **2 erros**.
  - Cálculo: $30 \times (1 - 0,93) = 2,1 \rightarrow$ no máximo **2 erros** ($28/30 \approx 0,933$).
- **Para recall $\ge 0,90$ por espécie (10 flores/espécie):** máximo de **1 erro por espécie**.
  - Cálculo: $10 \times (1 - 0,90) = 1$ erro ($9/10 = 0,900$).

### d) Critério de sucesso mensurável no formato do Canvas (2 pontos)

- **Métricas:** Acurácia global, menor recall entre as 3 espécies (classificação) e $R^2$ (regressão).
- **Baseline:** Acurácia `0,333` (classe mais frequente) e $R^2 = 0,000$ (média do treino).
- **Metas:** Acurácia $\ge 0,93$, recall $\ge 0,90$ em cada espécie e $R^2 \ge 0,90$.
- **Conjunto de avaliação:** Conjunto de teste isolado (30 flores, 10 por espécie).

---

## 📈 Gráficos desta Questão

Esta aula concentra-se em definições conceituais, tabelas de análise e consolidação de resultados (sem geração de figura dedicada no notebook). Consulte todas as figuras do projeto na [Galeria de Gráficos](../../graficos/README.md).

---

[⬅️ Questão 01](../questao_01/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 03](../questao_03/README.md)
