[⬅️ Questão 05](../questao_05/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 07](../questao_07/README.md)

---

# 📝 Questão 06 — Aula 6 — Regressão linear: previsão do comprimento da pétala

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Modelos supervisionados |
| **Referência no Notebook** | Células 6.1 a 6.3; Tabelas 6.1 a 6.5; Figura 6.1 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

São treinados e comparados três modelos de Regressão Linear para prever `comp_petala`: (1) simples usando só `larg_petala`, (2) múltipla com as 3 medidas numéricas e (3) múltipla com as 3 medidas + espécie (via `Pipeline` com *one-hot*). Avaliam-se MAE, RMSE, $R^2$ e o diagnóstico visual dos resíduos.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Modelo | MAE (cm) | RMSE (cm) | $R^2$ |
|---|---:|---:|---:|
| Baseline: média do treino | 1,559 | 1,758 | -0,002 |
| 1. Simples (`larg_petala`) | 0,431 | 0,536 | 0,907 |
| 2. Múltipla (3 medidas) | 0,225 | 0,284 | 0,974 |
| 3. Múltipla (3 medidas + espécie) | 0,174 | 0,233 | 0,982 |

Reta simples: $b_0 = 1,0657$ e $b_1 = 2,2450$. Meta: $R^2 \ge 0,90$.

---

## ✅ Questão e Respostas

### a) Previsões pela reta simples e interpretação de $b_1$ (3 pontos)

- Para `larg_petala = 1,0 cm`: $\hat{y} = 1,0657 + 2,2450 \times 1,0 = \mathbf{3,3107\text{ cm}}$
- Para `larg_petala = 2,0 cm`: $\hat{y} = 1,0657 + 2,2450 \times 2,0 = \mathbf{5,5557\text{ cm}}$
- **Interpretação de $b_1$:** cada aumento de $1\text{ cm}$ na largura da pétala está associado, em média, a um aumento de **$2,2450\text{ cm}$** no comprimento da pétala.

### b) Queda percentual do MAE e comparação com baseline/meta (3 pontos)

- **Queda percentual (Modelo 1 → Modelo 3):**
  $$\frac{0,431 - 0,174}{0,431} \times 100\% = \frac{0,257}{0,431} \times 100\% \approx \mathbf{59,63\%}$$
- **Superam baseline e meta?** **Sim**, todos os três modelos superam o baseline ($R^2 = -0,002$) e a meta do projeto ($R^2 \ge 0,90$).

### c) Análise dos resíduos (2 pontos)

- **Média perto de zero (`0,060 cm`):** indica ausência de viés sistemático (o modelo não superestima nem subestima de forma consistente).
- **Padrão curvo:** indicaria uma relação não linear que o modelo linear não conseguiu capturar.

### d) Significado do coeficiente `especie_virginica = 1,886` (2 pontos)

Mantendo as três medidas numéricas constantes, uma flor da espécie ***virginica*** tem, em média, **$1,886\text{ cm}$ a mais** no comprimento da pétala em relação à espécie de referência (***setosa***).

---

## 📈 Gráficos desta Questão

### Figura 6.1 — Diagnóstico da Regressão Linear (modelo 3): previsto × real e resíduos

![Figura 6.1 — Diagnóstico da Regressão Linear (modelo 3): previsto × real e resíduos](../../graficos/fig_06_01_diagnostico_regressao_linear.png)

🔗 [Abrir imagem em tela cheia (`fig_06_01_diagnostico_regressao_linear.png`)](../../graficos/fig_06_01_diagnostico_regressao_linear.png)


---

[⬅️ Questão 05](../questao_05/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 07](../questao_07/README.md)
