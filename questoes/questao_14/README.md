[⬅️ Questão 13](../questao_13/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 15](../questao_15/README.md)

---

# 📝 Questão 14 — Aula 14 — Aprendizado não supervisionado I: K-Means por dentro

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Agrupamento e redução de dimensionalidade |
| **Referência no Notebook** | Células 14.1 a 14.3; Tabelas 14.1 a 14.4; Figura 14.1 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

A coluna `especie` é escondida e as 4 medidas são padronizadas. O algoritmo K-Means é implementado do zero em NumPy (em 2 variáveis) para acompanhar visualmente cada iteração dos centroides e comparado ao scikit-learn. Depois, testa-se o impacto da inicialização (`random` vs. `k-means++`) nas 4 medidas em 8 sementes diferentes.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Inicialização | Inércia mínima | Inércia máxima | ARI mínimo | ARI máximo |
|---|---:|---:|---:|---:|
| `k-means++` | 140,966 | 142,111 | 0,592 | 0,645 |
| `random` | 140,966 | 192,037 | 0,429 | 0,645 |

---

## ✅ Questão e Respostas

### a) Passos do algoritmo K-Means implementado no notebook (3 pontos)

1. Sortear $k$ flores iniciais como centroides.
2. Calcular a distância de cada flor a todos os centroides e atribuir cada flor ao centroide mais próximo.
3. Recalcular cada centroide como a média das flores do seu grupo.
4. Repetir os passos 2 e 3 até os centroides pararem de mudar (convergência) ou atingir o máximo de iterações.

### b) O que é inércia e por que padronizar antes de agrupar (2 pontos)

- **Inércia:** soma das distâncias ao quadrado de cada ponto até o centroide do seu grupo (mede compacidade).
- **Padronização:** como o K-Means usa distância euclidiana, padronizar evita que variáveis de maior escala dominem os grupos.

### c) Por que `random` chegou à inércia 192,037 e regra prática (3 pontos)

A inicialização aleatória pode sortear centroides mal distribuídos e ficar presa em um mínimo local ruim (`192,037`). **Regra prática:** usar sempre `init='k-means++'`, múltiplas tentativas (`n_init >= 10`) e semente fixa (`random_state`).

### d) O que é ARI e por que usar a espécie apenas no final (2 pontos)

O **ARI** (*Adjusted Rand Index*, de 0 a 1) mede a concordância entre os grupos encontrados e rótulos conhecidos (`1` = igual; `0` = acaso). A espécie fica escondida durante o agrupamento porque o método é **não supervisionado**, servindo apenas como auditoria final didática.

---

## 📈 Gráficos desta Questão

### Figura 14.1 — K-Means em ação: evolução dos centroides por iteração

![Figura 14.1 — K-Means em ação: evolução dos centroides por iteração](../../graficos/fig_14_01_kmeans_iteracoes.png)

🔗 [Abrir imagem em tela cheia (`fig_14_01_kmeans_iteracoes.png`)](../../graficos/fig_14_01_kmeans_iteracoes.png)


---

[⬅️ Questão 13](../questao_13/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 15](../questao_15/README.md)
