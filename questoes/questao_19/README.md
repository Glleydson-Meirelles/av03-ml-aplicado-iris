[⬅️ Questão 18](../questao_18/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 20](../questao_20/README.md)

---

# 📝 Questão 19 — Aula 19 — Comunicação de resultados: confiança e resumo executivo

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Reprodutibilidade, comunicação e apresentação final |
| **Referência no Notebook** | Células 19.1 a 19.4; Tabelas 19.1 a 19.5; Figura 19.1 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Organizam-se os números do notebook para o relatório técnico e para o resumo executivo de até 5 linhas sem jargão. Agrupam-se as previsões da validação cruzada por faixas de confiança (maior probabilidade) para propor uma regra operacional de encaminhamento ao especialista e aplica-se a rubrica do ensaio.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Faixa de confiança | Flores | Acertos | Taxa de acerto |
|---|---:|---:|---:|
| `< 0,60` | 3 | 1 | 0,333 |
| `0,60 a 0,80` | 25 | 22 | 0,880 |
| `0,80 a 0,95` | 44 | 44 | 1,000 |
| `>= 0,95` | 48 | 48 | 1,000 |

---

## ✅ Questão e Respostas

### a) Totais, acurácia geral e localização dos erros (2 pontos)

- **Total de flores:** $3 + 25 + 44 + 48 = \mathbf{120}$
- **Acertos:** $1 + 22 + 44 + 48 = \mathbf{115}$ | **Erros:** $120 - 115 = \mathbf{5}$
- **Acurácia geral:** $\frac{115}{120} \approx \mathbf{0,958}$ (`95,8%`)
- **Faixas dos erros:** 2 erros na faixa `< 0,60` e 3 erros na faixa `0,60 a 0,80` (zero erros acima de `0,80`).

### b) Regra "confiança < 0,80 vai ao botânico" (3 pontos)

- **Encaminhadas:** $3 + 25 = \mathbf{28}$ flores ($\frac{28}{120} = \mathbf{23,3\%}$).
- **Erros capturados:** **5 de 5 erros** (`100%` dos erros).
- **Custo:** o botânico revisa cerca de 1 em cada 4 flores, incluindo 23 flores que o modelo já havia acertado.

### c) Resumo de até 5 linhas, sem jargão, para um gestor (3 pontos)

> Medimos 150 flores de íris (3 espécies) e treinamos modelos para identificar a espécie a partir de quatro medidas. Em 30 flores nunca vistas, o melhor modelo acertou 93% (intervalo provável: 83% a 100%). A espécie *setosa* é reconhecida com facilidade; o desafio está em separar *versicolor* de *virginica*. O comprimento da pétala é estimado com erro médio de 0,2 cm. Como a base é pequena, casos duvidosos devem ser conferidos por um especialista.

### d) Conversão da rubrica do ensaio (notas 4, 3, 3, 4) (2 pontos)

- **Fórmula:** $\text{Nota} = \frac{\sum \text{notas}}{4 \times \text{nº de critérios}} \times 10$
- **Cálculo:** $\frac{4 + 3 + 3 + 4}{4 \times 4} \times 10 = \frac{14}{16} \times 10 = \mathbf{8,75}$ (ou **`8,8`** com uma casa decimal).

---

## 📈 Gráficos desta Questão

### Figura 19.1 — Confiança do modelo × taxa de acerto (regra de encaminhamento)

![Figura 19.1 — Confiança do modelo × taxa de acerto (regra de encaminhamento)](../../graficos/fig_19_01_confianca_vs_acerto.png)

🔗 [Abrir imagem em tela cheia (`fig_19_01_confianca_vs_acerto.png`)](../../graficos/fig_19_01_confianca_vs_acerto.png)


---

[⬅️ Questão 18](../questao_18/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 20](../questao_20/README.md)
