[⬅️ Questão 11](../questao_11/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 13](../questao_13/README.md)

---

# 📝 Questão 12 — Aula 12 — Métricas de regressão e validação cruzada

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Avaliação, validação cruzada e laboratório |
| **Referência no Notebook** | Células 12.1 a 12.3; Tabelas 12.1 a 12.5; Figuras 12.1 e 12.2 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Demonstram-se as fórmulas diretas de MAE, RMSE e $R^2$ passo a passo, evidencia-se a instabilidade de uma única divisão treino/validação (repetindo o sorteio do k-NN 100 vezes, com variação de `0,833` a `1,000`) e aplica-se a **validação cruzada de 5 dobras** nas 120 flores de desenvolvimento.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

Cinco erros individuais (`real - previsto`): `-0,161`; `0,001`; `0,028`; `-0,274`; `0,012`.

Estatísticas do k-NN em 100 divisões: Média `0,945`, Desvio `0,038`, Mínimo `0,833`, Máximo `1,000`, Amplitude `0,167`.

---

## ✅ Questão e Respostas

### a) Cálculo do MAE e RMSE das 5 flores e por que RMSE > MAE (3 pontos)

- **MAE:**
  $$\text{MAE} = \frac{|-0,161| + |0,001| + |0,028| + |-0,274| + |0,012|}{5} = \frac{0,476}{5} = \mathbf{0,0952\text{ cm}}$$
- **RMSE:**
  $$\text{RMSE} = \sqrt{\frac{0,025921 + 0,000001 + 0,000784 + 0,075076 + 0,000144}{5}} = \sqrt{0,0203852} \approx \mathbf{0,1428\text{ cm}}$$
- **Por que RMSE > MAE:** ao elevar os erros ao quadrado, o RMSE penaliza de forma mais forte os erros grandes (`-0,274` e `-0,161`).

### b) Interpretação e fórmula de $R^2 = 0,982$ (2 pontos)

Significa que o modelo explica **$98,2\%$** da variabilidade do comprimento da pétala. Calcula-se por $R^2 = 1 - \frac{\text{SQ}_{\text{res}}}{\text{SQ}_{\text{tot}}}$, razão entre a soma dos quadrados dos resíduos e a soma total dos quadrados em torno da média.

### c) Diferença em flores (0,833 a 1,000) e lição do notebook (2 pontos)

Em 30 flores, a amplitude de `0,167` equivale a **$30 \times 0,167 = 5$ flores** (entre 25 e 30 acertos). **Lição:** em bases pequenas, uma única divisão depende da sorte do sorteio — use validação cruzada.

### d) Validação única × validação cruzada de 5 dobras (3 pontos)

- Mostra que a nota alta do k-NN na validação única (`0,967`) foi favorecida pelo sorteio; na validação cruzada de 5 dobras, a regressão logística (`0,958 ± 0,029`) superou o k-NN (`0,925 ± 0,019`).
- **Flores por dobra:** $\frac{120}{5} = \mathbf{24\text{ flores}}$ por dobra.

---

## 📈 Gráficos desta Questão

### Figura 12.1 — Instabilidade da acurácia do k-NN em 100 divisões treino/validação

![Figura 12.1 — Instabilidade da acurácia do k-NN em 100 divisões treino/validação](../../graficos/fig_12_01_instabilidade_100_divisoes.png)

🔗 [Abrir imagem em tela cheia (`fig_12_01_instabilidade_100_divisoes.png`)](../../graficos/fig_12_01_instabilidade_100_divisoes.png)

### Figura 12.2 — Variação da acurácia entre as 5 dobras da validação cruzada

![Figura 12.2 — Variação da acurácia entre as 5 dobras da validação cruzada](../../graficos/fig_12_02_validacao_cruzada_5_dobras.png)

🔗 [Abrir imagem em tela cheia (`fig_12_02_validacao_cruzada_5_dobras.png`)](../../graficos/fig_12_02_validacao_cruzada_5_dobras.png)


---

[⬅️ Questão 11](../questao_11/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 13](../questao_13/README.md)
