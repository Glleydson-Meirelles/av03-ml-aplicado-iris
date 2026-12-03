[⬅️ Questão 19](../questao_19/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | 🏁 Última Questão

---

# 📝 Questão 20 — Aula 20 — Apresentação final e Canvas previsto × realizado

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Reprodutibilidade, comunicação e apresentação final |
| **Referência no Notebook** | Células 20.1 a 20.6; Tabelas 20.1 a 20.12 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Consolida-se o painel final do projeto: roteiro cronometrado de 10 minutos + 5 de perguntas, rubrica ponderada da apresentação, conferência das 10 entregas, comparativo **Canvas Previsto × Realizado**, registro completo de experimentos, mapa das 12 técnicas do curso e glossário.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Critério definido na Aula 2 | Meta | Resultado no teste | Situação |
|---|---:|---:|:---:|
| Acurácia $\ge 0,93$ | 0,930 | **0,933** | Meta atingida |
| Menor recall por espécie $\ge 0,90$ | 0,900 | **0,900** | Meta atingida |
| $R^2 \ge 0,90$ (`comp_petala`) | 0,900 | **0,970** | Meta atingida |

---

## ✅ Questão e Respostas

### a) Cálculo da nota da apresentação (notas 3, 4, 4, 3, 2, 4) (2 pontos)

Pesos: `2,5`; `2,0`; `1,5`; `1,5`; `1,5`; `1,0`.
$$\text{Nota} = \frac{3}{4}(2,5) + \frac{4}{4}(2,0) + \frac{4}{4}(1,5) + \frac{3}{4}(1,5) + \frac{2}{4}(1,5) + \frac{4}{4}(1,0)$$
$$\text{Nota} = 1,875 + 2,000 + 1,500 + 1,125 + 0,750 + 1,000 = \mathbf{8,25\text{ pontos}}$$

### b) Verificação do roteiro de 10 min e ajuste de tempo (2 pontos)

- **Soma:** $1,0 + 1,5 + 2,0 + 2,0 + 1,5 + 1,5 + 0,5 = \mathbf{10,0\text{ minutos}}$ (exato).
- **Qual bloco encurtar em 1 min:** encurtaria **"Dados e preparação"** ou **"Grupos naturais"**, preservando integralmente os resultados no teste, limitações e recomendações éticas.

### c) Canvas previsto × realizado: meta mais frágil e declaração à plateia (3 pontos)

- **Todas atingidas?** **Sim** (`0,933 >= 0,930`; `0,900 >= 0,900`; `0,970 >= 0,900`).
- **Mais frágeis:** a **acurácia** e o **menor recall** — 1 único erro a mais derrubaria a acurácia para `0,900` e o recall para `0,800`.
- **O que declarar:** ser transparente sobre o teste pequeno (30 flores) e relatar sempre o **intervalo de confiança de 95% (`0,83` a `1,00`)**, não apenas o valor pontual.

### d) Resposta à plateia: "Por que escolheram o modelo mais simples?" (3 pontos)

> Na validação cruzada repetida (5×3), o SVM obteve a maior média (`0,972 ± 0,026`), mas a Regressão Logística (`0,958 ± 0,031`) ficou dentro de 1 desvio-padrão do melhor (`0,972 - 0,026 = 0,946`), sendo estatisticamente equivalente. Pela regra da simplicidade definida previamente, escolhemos a Regressão Logística (complexidade 1) por ter menor risco de *overfitting*, maior transparência e probabilidades fáceis de auditar em campo.

---

## 📈 Gráficos desta Questão

Esta aula concentra-se em definições conceituais, tabelas de análise e consolidação de resultados (sem geração de figura dedicada no notebook). Consulte todas as figuras do projeto na [Galeria de Gráficos](../../graficos/README.md).

---

[⬅️ Questão 19](../questao_19/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | 🏁 Última Questão
