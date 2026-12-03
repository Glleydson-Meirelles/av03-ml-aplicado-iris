[⬅️ Questão 15](../questao_15/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 17](../questao_17/README.md)

---

# 📝 Questão 16 — Aula 16 — Agrupamento hierárquico, DBSCAN e comparação de métodos

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Agrupamento e redução de dimensionalidade |
| **Referência no Notebook** | Células 16.1 a 16.4; Tabelas 16.1 a 16.4; Figuras 16.1 a 16.4 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Comparam-se ligações do agrupamento hierárquico (`ward`, `complete`, `average`, `single`) com dendrograma, calibra-se o parâmetro `eps` do DBSCAN pelo gráfico do 5º vizinho (regra: $\ge 2$ grupos e $\le 10\%$ de ruído) e confrontam-se K-Means, Hierárquico e DBSCAN tanto em formas sintéticas (luas, círculos, blocos) quanto na base Iris.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Método / parâmetro | Grupos | Detalhe | ARI | Silhueta |
|---|---:|---|---:|---:|
| Hierárquico `ward` | 3 | 71 / 49 / 30 | 0,615 | 0,446 |
| Hierárquico `single` | 3 | 100 / 49 / 1 | 0,558 | 0,503 |
| DBSCAN `eps = 0,3` | 3 | 120 ruídos (80%) | 0,088 | 0,637 |
| DBSCAN `eps = 0,7` | 2 | 8 ruídos (5,3%) | 0,532 | 0,610 |

---

## ✅ Questão e Respostas

### a) Silhueta alta da ligação `single` e o que o dendrograma mostra (2 pontos)

- A ligação `single` une flores em "corrente" e isola uma única flor extrema (`100/49/1`), inflando artificialmente a silhueta (`0,503`) — mostrando que uma métrica isolada pode enganar.
- O **dendrograma** mostra a sequência completa de fusões e as distâncias entre grupos; um corte horizontal define quantos grupos serão formados.

### b) `eps`, `min_samples` e escolha de `eps = 0,7` (3 pontos)

- `eps` é o raio da vizinhança; `min_samples` é o mínimo de pontos nesse raio para um ponto ser central (pontos fora de regiões densas viram ruído `-1`).
- `eps = 0,3` foi rejeitado por gerar **80% de ruído** (`120/150`).
- `eps = 0,7` gerou 2 grupos ($\ge 2$) e apenas **$\frac{8}{150} \times 100\% = 5,33\%$** de ruído ($\le 10\%$), atendendo à regra com a maior silhueta.

### c) K-Means × DBSCAN em luas e círculos sintéticos (3 pontos)

O K-Means pressupõe grupos esféricos/convexos em torno de centroides, falhando em formas curvas ou aninhadas (ARI `0,247` e `-0,003`). O DBSCAN agrupa por conectividade de densidade, capturando formas arbitrárias com ARI `1,000`.

### d) Recomendação ao botânico na base Iris (2 pontos)

- **Para descrever "três espécies":** **K-Means ($k = 3$)** (ARI `0,620`) ou **Hierárquico `ward`** (ARI `0,615`), que geram 3 grupos equilibrados e fáceis de interpretar.
- **Para a estrutura natural de densidade:** **DBSCAN (`eps = 0,7`)**, que revela organicamente os 2 blocos densos (*setosa* e *versicolor*+*virginica*) com maior silhueta (`0,610`).

---

## 📈 Gráficos desta Questão

### Figura 16.1 — Dendrograma do agrupamento hierárquico (ligação ward)

![Figura 16.1 — Dendrograma do agrupamento hierárquico (ligação ward)](../../graficos/fig_16_01_hierarquico_dendrograma.png)

🔗 [Abrir imagem em tela cheia (`fig_16_01_hierarquico_dendrograma.png`)](../../graficos/fig_16_01_hierarquico_dendrograma.png)

### Figura 16.2 — Gráfico da distância ao 5º vizinho para escolha de eps no DBSCAN

![Figura 16.2 — Gráfico da distância ao 5º vizinho para escolha de eps no DBSCAN](../../graficos/fig_16_02_dbscan_joelho_eps.png)

🔗 [Abrir imagem em tela cheia (`fig_16_02_dbscan_joelho_eps.png`)](../../graficos/fig_16_02_dbscan_joelho_eps.png)

### Figura 16.3 — K-Means × Hierárquico (single) × DBSCAN em dados sintéticos

![Figura 16.3 — K-Means × Hierárquico (single) × DBSCAN em dados sintéticos](../../graficos/fig_16_03_comparacao_sinteticos.png)

🔗 [Abrir imagem em tela cheia (`fig_16_03_comparacao_sinteticos.png`)](../../graficos/fig_16_03_comparacao_sinteticos.png)

### Figura 16.4 — Comparação dos três métodos de agrupamento no plano das pétalas

![Figura 16.4 — Comparação dos três métodos de agrupamento no plano das pétalas](../../graficos/fig_16_04_comparacao_metodos_iris.png)

🔗 [Abrir imagem em tela cheia (`fig_16_04_comparacao_metodos_iris.png`)](../../graficos/fig_16_04_comparacao_metodos_iris.png)


---

[⬅️ Questão 15](../questao_15/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 17](../questao_17/README.md)
