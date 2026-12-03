⬅️ Início das Questões | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 02](../questao_02/README.md)

---

# 📝 Questão 01 — Aula 1 — Programação tradicional × Aprendizado de Máquina

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Fundamentos, Canvas, dados e EDA |
| **Referência no Notebook** | Células 1.2 e 1.3; Tabelas 1.4 e 1.5 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Nesta etapa inicial, a base `iris.csv` (150 flores, 3 espécies e 4 medidas em cm) é carregada e padronizada para nomes curtos em português. O notebook apresenta o ciclo completo de 6 etapas de um projeto de Machine Learning, classifica os tipos de problema (supervisionado e não supervisionado) e compara uma **regra escrita à mão** (acurácia `0,960` na metade B) contra uma **árvore de decisão de profundidade 2** treinada apenas na metade A (acurácia `0,907` na metade B), evidenciando o risco de vazamento quando regras são criadas observando todos os dados.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Abordagem | Quem define os limites? | Acurácia na metade B |
|---|---|---:|
| Regra escrita à mão | A pessoa, olhando os gráficos | **0,960** |
| Regra aprendida (árvore, profundidade 2) | O algoritmo, com a metade A | **0,907** |

Regras aprendidas pela árvore: `comp_petala <= 2,70` → **setosa**; `2,70 < comp_petala <= 4,95` → **versicolor**; `comp_petala > 4,95` → **virginica**.

---

## ✅ Questão e Respostas

### a) Classificação das perguntas do projeto (3 pontos)

- **(i) Qual é a espécie desta flor?** → **Classificação (Supervisionada)**: alvo categórico (*setosa*, *versicolor*, *virginica*).
- **(ii) Qual é o comprimento da pétala?** → **Regressão (Supervisionada)**: alvo numérico contínuo em cm.
- **(iii) Existem grupos naturais de flores?** → **Agrupamento (Não supervisionada)**: não há resposta conhecida prévia.
- **(iv) Como resumir 4 medidas em 2 para desenhar um gráfico?** → **Redução de dimensionalidade (Não supervisionada)**: resume variáveis sem alvo para visualização.

### b) Regra manual (0,960) × Árvore aprendida (0,907) (3 pontos)

Não se pode concluir que a regra manual é melhor porque houve **vazamento de dados (*data leakage*)**. A pessoa definiu os limites olhando os gráficos da base inteira (incluindo a metade B usada na conferência), tornando a acurácia de `0,960` artificialmente otimista. A árvore aprendeu apenas com a metade A, entregando uma nota honesta (`0,907`) em dados nunca vistos.

### c) Aplicação das regras da árvore (2 pontos)

- `comp_petala = 1,8 cm` ($1,8 \le 2,70$) → **setosa**
- `comp_petala = 4,6 cm` ($2,70 < 4,6 \le 4,95$) → **versicolor**
- `comp_petala = 5,3 cm` ($5,3 > 4,95$) → **virginica**

### d) Por que medir desempenho em dados inéditos? (2 pontos)

Porque o desempenho medido nos mesmos dados usados para criar a regra é otimista — o modelo pode ter decorado casos específicos — e apenas dados novos comprovam sua real capacidade de generalização.

---

## 📈 Gráficos desta Questão

Esta aula concentra-se em definições conceituais, tabelas de análise e consolidação de resultados (sem geração de figura dedicada no notebook). Consulte todas as figuras do projeto na [Galeria de Gráficos](../../graficos/README.md).

---

⬅️ Início das Questões | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 02](../questao_02/README.md)
