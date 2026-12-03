[⬅️ Questão 06](../questao_06/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 08](../questao_08/README.md)

---

# 📝 Questão 07 — Aula 7 — Regressão logística: probabilidade, odds e limiar

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Modelos supervisionados |
| **Referência no Notebook** | Células 7.1 a 7.3; Tabelas 7.1 a 7.4; Figura 7.1 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Apresenta-se a Regressão Logística binária ("a flor é virginica?") com a função sigmoide, interpretação de *odds ratios* e variação do limiar de decisão (`0,20` a `0,80`), além da extensão multinomial (*softmax*) para classificar as 3 espécies simultaneamente e inspecionar os casos de menor confiança.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Limiar | Previstas como virginica | Precisão | Recall | F1 |
|---:|---:|---:|---:|---:|
| 0,20 | 15 | 0,67 | 1,00 | 0,80 |
| 0,50 | 10 | 0,90 | 0,90 | 0,90 |
| 0,80 | 6 | 1,00 | 0,60 | 0,75 |

Na validação há 10 *virginicas* em 30 flores. Coeficientes padronizados: `comp_petala = 1,769` (OR `5,862`), `larg_petala = 2,839` (OR `17,107`).

---

## ✅ Questão e Respostas

### a) Cálculo da sigmoide $p = 1 / (1 + e^{-z})$ (2 pontos)

- $z = 0$: $p = \frac{1}{1 + e^0} = \frac{1}{2} = \mathbf{0,500}$
- $z = 2$: $p = \frac{1}{1 + e^{-2}} = \frac{1}{1 + 1/7,389} \approx \frac{1}{1,1353} \approx \mathbf{0,881}$
- $z = -2$: $p = \frac{1}{1 + e^{2}} = \frac{1}{1 + 7,389} = \frac{1}{8,389} \approx \mathbf{0,119}$

### b) Interpretação do *odds ratio* de 17,107 para `larg_petala` (2 pontos)

Mantendo `comp_petala` constante, cada aumento de **1 desvio-padrão** na largura da pétala multiplica por **$17,107$ vezes** as chances (*odds*) de a flor ser *virginica*.

### c) Virginicas verdadeiras encontradas e compromisso precisão × recall (3 pontos)

Com 10 *virginicas* reais ($\text{VP} = \text{Recall} \times 10$):
- **Limiar 0,20:** **10** encontradas (5 falsos alarmes).
- **Limiar 0,50:** **9** encontradas (1 falso alarme).
- **Limiar 0,80:** **6** encontradas (0 falsos alarmes).
- **Compromisso:** limiar baixo eleva o *recall* mas aumenta falsos alarmes (reduz *precisão*); limiar alto eleva a *precisão* mas deixa passar positivos reais (reduz *recall*).

### d) Limiar para triagem crítica e quem decide (3 pontos)

- **Limiar preferido:** **0,20**, pois garante *recall* de `1,00` (100%), evitando perder qualquer *virginica*.
- **Quem decide:** é uma decisão de **negócio / domínio**, baseada no custo relativo de falsos negativos e falsos positivos.

---

## 📈 Gráficos desta Questão

### Figura 7.1 — Função sigmoide e fronteira de decisão da Regressão Logística

![Figura 7.1 — Função sigmoide e fronteira de decisão da Regressão Logística](../../graficos/fig_07_01_sigmoide_fronteira_logistica.png)

🔗 [Abrir imagem em tela cheia (`fig_07_01_sigmoide_fronteira_logistica.png`)](../../graficos/fig_07_01_sigmoide_fronteira_logistica.png)


---

[⬅️ Questão 06](../questao_06/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 08](../questao_08/README.md)
