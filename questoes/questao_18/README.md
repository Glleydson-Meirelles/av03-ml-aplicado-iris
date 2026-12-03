[⬅️ Questão 17](../questao_17/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 19](../questao_19/README.md)

---

# 📝 Questão 18 — Aula 18 — Reprodutibilidade, interpretabilidade e análise de erros

| Campo | Informação |
|---|---|
| **Avaliação** | AV03 — Machine Learning Aplicado (60h) |
| **Bloco Temático** | Reprodutibilidade, comunicação e apresentação final |
| **Referência no Notebook** | Células 18.1 a 18.6; Tabelas 18.1 a 18.8; Figuras 18.1 e 18.2 |
| **Pontuação** | 10 pontos (itens `a` a `d`) |
| **Arquivos relacionados** | [Notebook Colab (`.ipynb`)](../../notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [PDF das Questões](../../docs/01_AVALIACAO_AV03.pdf) |

---

## 🔍 O que está ocorrendo nesta etapa

Comprova-se o papel da semente fixa (`SEED = 42`), exportam-se todos os 6 artefatos de entrega (modelos `.joblib`, `metricas.json`, `requirements.txt`, `README.md` e `iris.csv`), revisa-se o fluxo Git/GitHub, comparam-se 3 técnicas de interpretabilidade (coeficientes, impureza e permutação + PDP) e inspecionam-se individualmente os 5 erros da validação cruzada.

---

## 📊 Dados de Referência (Notebook — `SEED = 42`)

| Medida | Logística (`|coef.|` médio) | Floresta (impureza) | Permutação (queda acc.) |
|---|---:|---:|---:|
| `larg_petala` | 1,622 | 0,440 | 0,202 |
| `comp_petala` | 1,081 | 0,419 | 0,186 |
| `larg_sepala` | 0,529 | 0,006 | 0,071 |
| `comp_sepala` | 0,661 | 0,136 | 0,061 |

---

## ✅ Questão e Respostas

### a) Valores distintos com e sem semente e indispensabilidade da semente (2 pontos)

- **Sem semente:** **2** valores distintos (`0,933` e `0,900`). **Com semente 42:** **1** valor (`0,933` em todas).
- Fixar a semente fixa os sorteios internos (divisões, *bootstrap*, inicializações), permitindo que qualquer pessoa reproduza exatamente o estudo.

### b) Seis arquivos da entrega, `.gitignore` e o que nunca subir (3 pontos)

- **6 arquivos:** `README.md` (documentação), `iris.csv` (dados), `metricas.json` (métricas do teste), `modelo_classificacao.joblib` (modelo de classificação salvo), `modelo_regressao.joblib` (modelo de regressão salvo) e `requirements.txt` (versões exatas das bibliotecas).
- **No `.gitignore`:** `__pycache__/`, `.ipynb_checkpoints/` ou modelos binários muito grandes.
- **Nunca subir ao GitHub:** senhas, chaves de API e dados pessoais reais (LGPD).

### c) Comparação das três importâncias e por que importância não é causa (2 pontos)

Todas concordam que `larg_petala` e `comp_petala` lideram, variando apenas a ordem das medidas de sépala porque cada técnica responde a uma pergunta diferente (peso linear, impureza ou queda ao embaralhar). Importância indica o que o modelo **usa**, não o que **causa** biologicamente a espécie.

### d) Acurácia global, recall por espécie em CV e ação sobre os erros (3 pontos)

- **Acurácia global (CV):** $\frac{40 + 38 + 37}{120} = \frac{115}{120} \approx \mathbf{0,958}$ (`95,8%`).
- **Recall por espécie:** *setosa* `1,000` (40/40); *versicolor* `0,950` (38/40); *virginica* `0,925` (37/40).
- **Onde estão e o que fazer:** os 5 erros ocorrem exclusivamente no par *versicolor*/*virginica* — encaminhar casos de baixa confiança dessa região para revisão de um botânico.

---

## 📈 Gráficos desta Questão

### Figura 18.1 — Importância das medidas: Logística, Random Forest e Permutação

![Figura 18.1 — Importância das medidas: Logística, Random Forest e Permutação](../../graficos/fig_18_01_interpretabilidade_importancias.png)

🔗 [Abrir imagem em tela cheia (`fig_18_01_interpretabilidade_importancias.png`)](../../graficos/fig_18_01_interpretabilidade_importancias.png)

### Figura 18.2 — Dependência Parcial (PDP) para a probabilidade de virginica

![Figura 18.2 — Dependência Parcial (PDP) para a probabilidade de virginica](../../graficos/fig_18_02_dependencia_parcial_pdp.png)

🔗 [Abrir imagem em tela cheia (`fig_18_02_dependencia_parcial_pdp.png`)](../../graficos/fig_18_02_dependencia_parcial_pdp.png)


---

[⬅️ Questão 17](../questao_17/README.md) | [📑 Índice de Questões](../README.md) | [📊 Galeria de Gráficos](../../graficos/README.md) | [🏠 README Principal](../../README.md) | [➡️ Questão 19](../questao_19/README.md)
