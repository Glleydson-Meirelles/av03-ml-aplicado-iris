[⬅️ Questão 02](../questao_02/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 04](../questao_04/README.md)

---

# 📝 Questão 03 — Aula 3 — Dicionário de dados e exploração inicial (EDA)

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Fundamentos, Canvas, dados e EDA |
| **Referência no Notebook** | Células 3.1 a 3.5; Tabelas 3.1 a 3.6; Figuras 3.1 a 3.3 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Realiza-se a Análise Exploratória de Dados (EDA): criação do dicionário de dados, cálculo de médias e desvios-padrão por espécie, visualização de histogramas, *boxplots*, gráficos de dispersão (*pairplot*) e matrizes de correlação (global vs. intra-espécie). Por fim, audita-se a procedência do `iris.csv` comparando-o com o `load_iris()` do scikit-learn (2 linhas divergentes no UCI: linhas 36 e 39).

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Espécie | `comp_petala` média (cm) | `comp_petala` desvio | `larg_petala` média (cm) | `larg_petala` desvio |
|---|---:|---:|---:|---:|
| setosa | 1,46 | 0,17 | 0,24 | 0,11 |
| versicolor | 4,26 | 0,47 | 1,33 | 0,20 |
| virginica | 5,55 | 0,55 | 2,03 | 0,27 |

---

## ✅ Questão e Respostas

### a) Qual medida separa melhor a setosa: `comp_petala` ou `larg_petala`? (3 pontos)

**`comp_petala`** separa melhor. A diferença entre a média da *setosa* ($1,46\text{ cm}$) e da *versicolor* ($4,26\text{ cm}$) é de **$2,80\text{ cm}$**, superando 11 desvios-padrão da *setosa* ($0,17\text{ cm}$) e quase 6 da *versicolor* ($0,47\text{ cm}$), deixando uma folga ampla sem sobreposição. Em `larg_petala`, a diferença ($1,33 - 0,24 = 1,09\text{ cm}$) é proporcionalmente menor em relação aos desvios ($0,11$ e $0,20\text{ cm}$).

### b) Correlação 0,96 prova causalidade? (3 pontos)

**Não**, correlação não prova causalidade. Observando as médias por espécie, a *setosa* possui pétalas curtas e estreitas ($1,46$ e $0,24$), a *versicolor* é intermediária ($4,26$ e $1,33$) e a *virginica* é longa e larga ($5,55$ e $2,03$). Assim, a correlação global de `0,96` decorre majoritariamente das diferenças entre as espécies, caindo drasticamente dentro de cada espécie isolada (na *setosa*, cai para `0,31`).

### c) Diferenças com o scikit-learn e boas práticas de registro (2 pontos)

O notebook verificou que a versão do scikit-learn corrige dois erros de digitação do arquivo original do repositório UCI (linhas 36 e 39). O projeto decidiu manter o arquivo `iris.csv` original sem alterações. Boas práticas exigem documentar a **fonte, versão e quaisquer diferenças ou correções** no dicionário de dados e no README.

### d) Sobreposição nos gráficos e previsão de erros (2 pontos)

O par que se sobrepõe é ***versicolor* e *virginica***. Isso antecipa que praticamente todos os erros de classificação ocorrerão na fronteira entre essas duas espécies, enquanto a *setosa* será separada sem erros.

---

## 📈 Gráficos desta Questão

### Figura 3.1 — Distribuição das quatro medidas (histogramas e boxplots por espécie)

![Figura 3.1 — Distribuição das quatro medidas (histogramas e boxplots por espécie)](../../graficos/fig_03_01_distribuicao_medidas.png)

🔗 [Abrir imagem em tela cheia (`fig_03_01_distribuicao_medidas.png`)](../../graficos/fig_03_01_distribuicao_medidas.png)

### Figura 3.2 — Dispersão entre pares de medidas, colorida pela espécie

![Figura 3.2 — Dispersão entre pares de medidas, colorida pela espécie](../../graficos/fig_03_02_dispersao_pares.png)

🔗 [Abrir imagem em tela cheia (`fig_03_02_dispersao_pares.png`)](../../graficos/fig_03_02_dispersao_pares.png)

### Figura 3.3 — Matriz de correlação entre as medidas (base toda vs. só setosa)

![Figura 3.3 — Matriz de correlação entre as medidas (base toda vs. só setosa)](../../graficos/fig_03_03_correlacao_medidas.png)

🔗 [Abrir imagem em tela cheia (`fig_03_03_correlacao_medidas.png`)](../../graficos/fig_03_03_correlacao_medidas.png)


---

[⬅️ Questão 02](../questao_02/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 04](../questao_04/README.md)
