[⬅️ Questão 08](../questao_08/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 10](../questao_10/README.md)

---

# 📝 Questão 09 — Aula 9 — Random Forest (classificação e regressão)

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Modelos supervisionados |
| **Referência no Notebook** | Células 9.1 a 9.3; Tabelas 9.1 a 9.6; Figura 9.1 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Explora-se o método de conjunto (*bagging*) com **Random Forest**: varredura de `n_estimators` e `min_samples_leaf` (escolhido `200` árvores e `min_samples_leaf = 8`), estimativa OOB (*out-of-bag*), comparação de estabilidade contra 100 árvores individuais em amostras *bootstrap*, importâncias médias com desvio entre árvores e comparação com a Regressão Linear no problema de regressão.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Medida | Importância média | Desvio entre árvores |
|---|---:|---:|
| `larg_petala` | 0,440 | 0,356 |
| `comp_petala` | 0,419 | 0,355 |
| `comp_sepala` | 0,136 | 0,233 |
| `larg_sepala` | 0,006 | 0,021 |

Floresta (200 árvores, `min_samples_leaf=8`): OOB `0,978`, validação `0,933`. 100 árvores individuais: média `0,911`, pior `0,767`, melhor `0,967`. Regressão: Floresta $R^2 = 0,983$ × Linear $R^2 = 0,982$.

---

## ✅ Questão e Respostas

### a) Construção da floresta e estabilidade frente a uma árvore (3 pontos)

- **Duas fontes de aleatoriedade:** (1) cada árvore treina em uma amostra sorteada com reposição (*bootstrap*); (2) em cada divisão, considera apenas um subconjunto aleatório de variáveis (`max_features`). A previsão final é a votação (ou média) das árvores.
- **Estabilidade:** árvores individuais variam de `0,767` a `0,967` (amplitude `0,200`, média `0,911`). A votação de 200 árvores cancela erros não compartilhados, alcançando `0,933` de forma estável.

### b) Acurácia OOB e fração fora do bootstrap (3 pontos)

- Cada árvore deixa de fora cerca de **$36,8\%$** ($e^{-1} \approx 1/3$) das amostras em cada sorteio *bootstrap*.
- A **acurácia OOB** (`0,978`) avalia cada flor apenas nas árvores que não a viram no treino, fornecendo uma validação interna sem gastar os conjuntos de validação ou teste.

### c) Escolha na regressão e limitação da Random Forest (2 pontos)

- **Escolha:** **Regressão Linear** ($R^2 = 0,982$), pois o desempenho é praticamente idêntico ao da floresta ($0,983$), sendo muito mais simples e explicável.
- **Limitação:** a Random Forest de regressão **não extrapola** — nunca prevê valores fora da faixa observada no treino.

### d) Significado do desvio alto (0,356) na importância de `larg_petala` (2 pontos)

Indica que `larg_petala` e `comp_petala` são altamente correlacionadas e dividem a importância entre si conforme o sorteio de variáveis em cada árvore; por isso, a média da floresta é muito mais confiável que uma árvore isolada.

---

## 📈 Gráficos desta Questão

### Figura 9.1 — Importância das medidas na Random Forest (média e desvio entre árvores)

![Figura 9.1 — Importância das medidas na Random Forest (média e desvio entre árvores)](../../graficos/fig_09_01_random_forest_importancia.png)

🔗 [Abrir imagem em tela cheia (`fig_09_01_random_forest_importancia.png`)](../../graficos/fig_09_01_random_forest_importancia.png)


---

[⬅️ Questão 08](../questao_08/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 10](../questao_10/README.md)
