[⬅️ Questão 14](../questao_14/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 16](../questao_16/README.md)

---

# 📝 Questão 15 — Aula 15 — Escolha de k e interpretação dos clusters

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Agrupamento e redução de dimensionalidade |
| **Referência no Notebook** | Células 15.1 a 15.3; Tabelas 15.1 a 15.4; Figuras 15.1 a 15.3 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Avalia-se o K-Means para $k$ de 2 a 8 usando quatro critérios (Inércia, Silhueta, Calinski-Harabasz e Davies-Bouldin). Define-se $k = 3$ por conhecimento de domínio, analisa-se o perfil médio e a tabela cruzada de pureza, exibe-se a silhueta flor a flor e testa-se o efeito surpreendente de **não padronizar**.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| k | Inércia | Silhueta | Davies-Bouldin | Contingência (k = 3) |
|---:|---:|---:|---:|---|
| 2 | 223,732 | 0,580 | 0,598 | — |
| 3 | 140,966 | 0,459 | 0,835 | G1: 50 setosa \| G2: 39 versicolor, 14 virginica \| G3: 11 versicolor, 36 virginica |
| 4 | 114,618 | 0,385 | 0,873 | — |

---

## ✅ Questão e Respostas

### a) Melhor k pela silhueta, escolha de k = 3 e lição (3 pontos)

- A silhueta aponta **$k = 2$** (`0,580`), refletindo 2 blocos naturais (*setosa* separada e *versicolor*+*virginica* sobrepostas).
- O notebook escolheu **$k = 3$** por razão de **domínio** (identificar as 3 espécies).
- **Lição:** indicadores orientam, mas a decisão final combina métricas e conhecimento do problema.

### b) Cálculo da pureza para k = 3 (2 pontos)

Rotulando cada grupo pela espécie majoritária (G1: 50 *setosa*; G2: 39 *versicolor*; G3: 36 *virginica*):
$$\text{Pureza} = \frac{50 + 39 + 36}{150} = \frac{125}{150} \approx \mathbf{0,833} \text{ (83,3\%)}$$
Os 25 erros concentram-se na fronteira *versicolor*/*virginica*.

### c) Queda da inércia e por que não usá-la sozinha (2 pontos)

- De $k = 2$ para $k = 3$: $223,732 - 140,966 = \mathbf{82,766}$.
- De $k = 3$ para $k = 4$: $140,966 - 114,618 = \mathbf{26,348}$ (cotovelo em $k = 3$).
- A inércia **sempre diminui** ao aumentar $k$ (zerando quando $k = n$), exigindo análise conjunta com silhueta, Davies-Bouldin e Calinski-Harabasz.

### d) Por que padronizar piorou o agrupamento e cuidado geral (3 pontos)

Como todas as medidas já estão em centímetros, ao padronizar a `larg_sepala` (pouco informativa para separar espécies) passou a ter o mesmo peso que `comp_petala` e `larg_petala` (muito informativas). **Cuidado geral:** padronize por padrão, mas sempre teste e confira o efeito no domínio.

---

## 📈 Gráficos desta Questão

### Figura 15.1 — Indicadores de escolha de k no K-Means (Inércia, Silhueta, CH e DB)

![Figura 15.1 — Indicadores de escolha de k no K-Means (Inércia, Silhueta, CH e DB)](../../graficos/fig_15_01_kmeans_indicadores_k.png)

🔗 [Abrir imagem em tela cheia (`fig_15_01_kmeans_indicadores_k.png`)](../../graficos/fig_15_01_kmeans_indicadores_k.png)

### Figura 15.2 — Grupos do K-Means (k = 3) ao lado das espécies reais

![Figura 15.2 — Grupos do K-Means (k = 3) ao lado das espécies reais](../../graficos/fig_15_02_kmeans_grupos_vs_especies.png)

🔗 [Abrir imagem em tela cheia (`fig_15_02_kmeans_grupos_vs_especies.png`)](../../graficos/fig_15_02_kmeans_grupos_vs_especies.png)

### Figura 15.3 — Silhueta individual de cada flor (k = 3)

![Figura 15.3 — Silhueta individual de cada flor (k = 3)](../../graficos/fig_15_03_kmeans_silhueta_flores.png)

🔗 [Abrir imagem em tela cheia (`fig_15_03_kmeans_silhueta_flores.png`)](../../graficos/fig_15_03_kmeans_silhueta_flores.png)


---

[⬅️ Questão 14](../questao_14/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 16](../questao_16/README.md)
