[⬅️ Questão 03](../questao_03/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 05](../questao_05/README.md)

---

# 📝 Questão 04 — Aula 4 — Qualidade dos dados: faltantes, duplicadas e outliers

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Preparação de dados e pipeline |
| **Referência no Notebook** | Células 4.1 a 4.4; Tabelas 4.1 a 4.6; Figura 4.1 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Como a base Iris original não tem faltantes, o notebook cria uma cópia didática com **14 defeitos artificiais** (12 `NaN`, 1 valor negativo e 1 vírgula deslocada) para testar e medir o erro (RMSE) de 5 estratégias de imputação. Na base real, inspeciona as 3 linhas duplicadas e os 4 candidatos a *outlier* pelo critério do IQR em `larg_sepala`, registrando todas as decisões em um diário de transformações.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Estratégia de imputação | RMSE nas 14 células (cm) |
|---|---:|
| k-NN (5 vizinhos) | 0,211 |
| Regressão iterativa | 0,261 |
| Média dentro da espécie | 0,322 |
| Média da coluna | 0,946 |
| Mediana da coluna | 1,010 |

Em `larg_sepala` (base real): $Q1 = 2,80\text{ cm}$ e $Q3 = 3,30\text{ cm}$.

---

## ✅ Questão e Respostas

### a) Cálculo dos limites do IQR para `larg_sepala` e análise de 4,4 e 2,0 cm (3 pontos)

- $\text{IQR} = Q3 - Q1 = 3,30 - 2,80 = 0,50\text{ cm}$
- $\text{Limite inferior} = Q1 - 1,5 \times \text{IQR} = 2,80 - 0,75 = \mathbf{2,05\text{ cm}}$
- $\text{Limite superior} = Q3 + 1,5 \times \text{IQR} = 3,30 + 0,75 = \mathbf{4,05\text{ cm}}$
- **Análise:** **Sim**, ambos são candidatos a *outlier*, pois $4,4 > 4,05\text{ cm}$ e $2,0 < 2,05\text{ cm}$.

### b) Justificativa para MANTER outliers e duplicadas (3 pontos)

- **Outliers mantidos:** são variações biológicas naturais esperadas em suas espécies (3 *setosas* de sépala larga e 1 *versicolor* de sépala estreita), não erros de medição.
- **Duplicadas mantidas:** com apenas 1 casa decimal e tratando-se de observações físicas, flores distintas podem ter as mesmas dimensões; remover 3 registros descartaria dados legítimos de uma base pequena.

### c) Ordenação das estratégias, padrão e por que calcular só no treino (3 pontos)

- **Ordem (menor → maior RMSE):** 1º k-NN (`0,211`) → 2º Regressão iterativa (`0,261`) → 3º Média dentro da espécie (`0,322`) → 4º Média da coluna (`0,946`) → 5º Mediana da coluna (`1,010`).
- **Padrão:** estratégias que aproveitam a correlação com outras medidas ou com a espécie erram muito menos.
- **Calcular só no treino:** evita vazamento de dados (*data leakage*) da validação e do teste para o pré-processamento.

### d) Por que restaram 14 células ausentes e não 12? (1 ponto)

Porque os **2 valores impossíveis** (1 negativo e 1 com vírgula deslocada) foram convertidos em `NaN` durante a limpeza, somando-se às 12 células originalmente apagadas ($12 + 2 = 14$).

---

## 📈 Gráficos desta Questão

### Figura 4.1 — Boxplots da base original (pontos vermelhos = fora do IQR)

![Figura 4.1 — Boxplots da base original (pontos vermelhos = fora do IQR)](../../graficos/fig_04_01_boxplots_outliers_iqr.png)

🔗 [Abrir imagem em tela cheia (`fig_04_01_boxplots_outliers_iqr.png`)](../../graficos/fig_04_01_boxplots_outliers_iqr.png)


---

[⬅️ Questão 03](../questao_03/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 05](../questao_05/README.md)
