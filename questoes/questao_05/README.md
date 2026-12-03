[⬅️ Questão 04](../questao_04/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 06](../questao_06/README.md)

---

# 📝 Questão 05 — Aula 5 — Escala, codificação, divisão estratificada e pipeline

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Preparação de dados e pipeline |
| **Referência no Notebook** | Células 5.1 a 5.5; Tabelas 5.1 a 5.8; Figura 5.1 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

As 150 flores são divididas de forma **estratificada** em 60% treino (90 flores), 20% validação (30 flores) e 20% teste "no cofre" (30 flores). O notebook demonstra os escalonadores (`StandardScaler`, `MinMaxScaler`, `RobustScaler`), a codificação *one-hot* vs. ordinal, constrói um `ColumnTransformer` dentro de um `Pipeline` sem vazamento e calcula os *baselines* (`DummyClassifier` e `DummyRegressor`).

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Conjunto | Total | setosa | versicolor | virginica |
|---|---:|---:|---:|---:|
| Treino (60%) | 90 | 30 | 30 | 30 |
| Validação (20%) | 30 | 10 | 10 | 10 |
| Teste — no cofre (20%) | 30 | 10 | 10 | 10 |

Parâmetros do treino: `comp_sepala` (média = `5,837`, desvio = `0,861`); `comp_petala` (mín = `1,10`, máx = `6,90`).

---

## ✅ Questão e Respostas

### a) Divisão estratificada e sua importância (2 pontos)

Significa manter exatamente a mesma proporção de cada espécie em todos os subconjuntos (1/3 de cada). Em uma base pequena de 150 flores, isso impede que o sorteio deixe alguma classe sub-representada na validação ou no teste.

### b) Cálculo de Z-score e Min-Max (3 pontos)

- **Z-score (`comp_sepala = 6,7 cm`):**
  $$z = \frac{6,7 - 5,837}{0,861} = \frac{0,863}{0,861} \approx \mathbf{1,002}$$
- **Min-Max (`comp_petala = 4,0 cm`):**
  $$x_{\text{norm}} = \frac{4,0 - 1,10}{6,90 - 1,10} = \frac{2,90}{5,80} = \mathbf{0,500}$$

### c) Parâmetros vindos apenas do treino e papel do Pipeline (3 pontos)

Média, desvio, mínimo e máximo devem ser calculados só no treino para evitar vazamento de dados, pois em produção o modelo desconhece dados futuros. O `Pipeline` garante isso executando `.fit()` apenas no treino e `.transform()` na validação e no teste.

### d) One-hot encoding com `drop='first'` vs. códigos 0, 1 e 2 (2 pontos)

- **Colunas geradas:** **2 colunas** (`especie_versicolor` e `especie_virginica`), deixando *setosa* como categoria de referência (`0` em ambas).
- **Por que não usar 0, 1 e 2:** as espécies não têm ordem natural; números sequenciais fariam o modelo supor falsamente uma relação matemática de grandeza entre elas.

---

## 📈 Gráficos desta Questão

### Figura 5.1 — As quatro medidas antes e depois do escalonamento

![Figura 5.1 — As quatro medidas antes e depois do escalonamento](../../graficos/fig_05_01_escalonamento_medidas.png)

🔗 [Abrir imagem em tela cheia (`fig_05_01_escalonamento_medidas.png`)](../../graficos/fig_05_01_escalonamento_medidas.png)


---

[⬅️ Questão 04](../questao_04/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 06](../questao_06/README.md)
