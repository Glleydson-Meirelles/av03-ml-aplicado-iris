# 🌸 Avaliação AV03 — Machine Learning Aplicado (Projeto Completo: Base Iris, Aulas 1 a 20)

> **Entrega Técnica (GitHub)** · Curso Técnico de Nível Médio em Inteligência Artificial — **CETAM** (Centro de Educação Tecnológica do Amazonas)

---

## 👤 Identificação Acadêmica

| Campo | Informação |
|---|---|
| **Instituição** | CETAM — Centro de Educação Tecnológica do Amazonas (Manaus - AM) |
| **Curso** | Técnico de Nível Médio em Inteligência Artificial |
| **Componente Curricular** | Machine Learning Aplicado — 60h |
| **Professora** | Priscila Gonçalves |
| **Aluno 1** | Glleydson Meirelles |
| **Aluno 2** | Jones Nunes |
| **Aluno 3** | José Almir |
| **Turma / Turno** | 2026/1 — Noturno |
| **Avaliação** | AV03 — Caderno de 20 Questões + Notebook Colab + Entrega Técnica GitHub |
| **Semente de Reprodutibilidade** | `SEED = 42` |

---

## 🎯 Objetivo do Projeto

Desenvolver, documentar e validar de ponta a ponta um projeto completo de **Machine Learning Aplicado** utilizando a base clássica **Iris** (150 flores, 3 espécies, 4 medidas em cm), cobrindo as seis etapas do ciclo de ML (Aulas 1 a 20) para responder a três perguntas centrais:

1. **Classificação (Supervisionado):** Qual é a **espécie** da flor (*setosa*, *versicolor* ou *virginica*) dadas as suas quatro medidas em campo?
2. **Regressão (Supervisionado):** Qual é o **comprimento da pétala** (`comp_petala`) dadas as demais medidas e a espécie?
3. **Agrupamento e Redução de Dimensionalidade (Não Supervisionado):** As flores formam **grupos naturais** sem consultar o rótulo da espécie, e como resumir 4 medidas em 2 dimensões para visualização?

---

## 🏆 Resultados Esperados e Consolidados (Canvas Previsto × Realizado)

Todos os números abaixo foram obtidos de forma 100% reproduzível com `SEED = 42`, mantendo o conjunto de **teste (30 flores, 10 por espécie) isolado no cofre** até a avaliação final na Aula 13:

### 1. Cumprimento das Metas do Canvas (Conjunto de Teste)

| Critério Definido (Aula 2) | Baseline | Meta no Teste | Resultado Realizado | IC 95% (Bootstrap) | Status |
|---|---:|---:|---:|:---:|:---:|
| **Acurácia (Classificação — Regressão Logística)** | 0,333 | $\ge 0,930$ | **0,933** (28/30) | 0,83 a 1,00 | ✅ Meta atingida |
| **Menor Recall por Espécie (Classificação)** | 0,000 | $\ge 0,900$ | **0,900** (9/10) | — | ✅ Meta atingida |
| **$R^2$ (Regressão — Regressão Linear)** | 0,000 | $\ge 0,900$ | **0,970** (MAE: 0,23 cm) | 0,94 a 0,99 | ✅ Meta atingida |

### 2. Destaques Técnicos das Etapas Principais

| Dimensão do Estudo | Resultado Principal | Onde Ver Detalhes |
|---|---|---|
| **Seleção de Modelo (CV repetida 5×3)** | SVM obteve `0,972 ± 0,026`; **Regressão Logística** obteve `0,958 ± 0,031` (dentro de 1 desvio: `>= 0,946`) e foi escolhida pela regra da simplicidade | [Questão 13](./questoes/questao_13/README.md) |
| **Análise de Confiança (CV 120 flores)** | Regra `"confiança < 0,80 vai ao botânico"` encaminha `23,3%` (28/120) e captura **100% dos erros (5/5)** | [Questão 19](./questoes/questao_19/README.md) · [Fig. 19.1](./graficos/fig_19_01_confianca_vs_acerto.png) |
| **Agrupamento Não Supervisionado** | K-Means (`k=3`): Pureza **83,3%**, ARI `0,620`; DBSCAN (`eps=0,7`): 2 blocos naturais, 5,3% ruído, Silhueta `0,610` | [Questão 15](./questoes/questao_15/README.md) · [Questão 16](./questoes/questao_16/README.md) |
| **Redução de Dimensionalidade (PCA)** | `PC1` (72,77%) + `PC2` (23,03%) retêm **95,80%** da variância; 3 componentes retêm **99,48%** | [Questão 17](./questoes/questao_17/README.md) · [Fig. 17.2](./graficos/fig_17_02_pca_projecao_2d.png) |
| **Interpretabilidade** | `larg_petala` e `comp_petala` lideram nos três métodos (Logística, Random Forest e Permutação) | [Questão 18](./questoes/questao_18/README.md) · [Fig. 18.1](./graficos/fig_18_01_interpretabilidade_importancias.png) |

> **Resumo Executivo (Linguagem Simples — sem jargão):**
> Medimos 150 flores de íris (três espécies) e treinamos modelos para descobrir a espécie a partir de quatro medidas. Em 30 flores nunca vistas, o modelo acertou **93%** delas (intervalo provável: **83% a 100%**). A espécie *setosa* é identificada sem falhas; o desafio está entre *versicolor* e *virginica*, que se parecem. O comprimento da pétala é estimado com erro médio de **0,2 cm**. Como a base é pequena, casos de baixa certeza devem ser conferidos por um especialista.

---

## 🔗 Visualização Rápida Compartilhada (Links Diretos por Pasta e Arquivo)

Cada pasta possui um `README.md` próprio para apresentação prévia e navegação imediata no GitHub:

| Pasta / Arquivo | Apresentação Prévia (`README.md`) | Acesso Direto aos Arquivos |
|---|---|---|
| **📄 Caderno de Questões (PDF)** | [📖 `docs/README.md`](./docs/README.md) | [📄 `01_AVALIACAO_AV03.pdf`](./docs/01_AVALIACAO_AV03.pdf) |
| **💻 Notebook Colab Preenchido** | [📖 `notebooks/README.md`](./notebooks/README.md) | [📓 `.ipynb` (Colab)](./notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) · [🐍 `.py` (Script)](./notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.py) |
| **📝 Questões 01 a 20 (Separadas)** | [📖 `questoes/README.md`](./questoes/README.md) | [Q01](./questoes/questao_01/README.md) · [Q02](./questoes/questao_02/README.md) · [Q03](./questoes/questao_03/README.md) · [Q04](./questoes/questao_04/README.md) · [Q05](./questoes/questao_05/README.md) · [Q06](./questoes/questao_06/README.md) · [Q07](./questoes/questao_07/README.md) · [Q08](./questoes/questao_08/README.md) · [Q09](./questoes/questao_09/README.md) · [Q10](./questoes/questao_10/README.md) · [Q11](./questoes/questao_11/README.md) · [Q12](./questoes/questao_12/README.md) · [Q13](./questoes/questao_13/README.md) · [Q14](./questoes/questao_14/README.md) · [Q15](./questoes/questao_15/README.md) · [Q16](./questoes/questao_16/README.md) · [Q17](./questoes/questao_17/README.md) · [Q18](./questoes/questao_18/README.md) · [Q19](./questoes/questao_19/README.md) · [Q20](./questoes/questao_20/README.md) |
| **📊 Galeria de Gráficos (33 Figuras)** | [📖 `graficos/README.md`](./graficos/README.md) | [🖼️ Ver todas as 33 figuras enumeradas (`Fig. 3.1` a `19.1`)](./graficos/README.md) |
| **🗃️ Base de Dados** | [📖 `data/README.md`](./data/README.md) | [📊 `iris.csv`](./data/iris.csv) |
| **🤖 Modelos e Métricas** | [📖 `models/README.md`](./models/README.md) | [📋 `metricas.json`](./models/metricas.json) · [📦 Classificação](./models/modelo_classificacao.joblib) · [📦 Regressão](./models/modelo_regressao.joblib) |
| **⚙️ Ambiente e Git** | — | [📄 `requirements.txt`](./requirements.txt) · [📄 `.gitignore`](./.gitignore) |

---

## 🗂️ Arquitetura e Organização do Repositório

```text
av03-ml-aplicado-iris/
├── README.md                                                    # Apresentação principal da AV03 (este arquivo)
├── .gitignore                                                   # Arquivos ignorados pelo Git
├── requirements.txt                                             # Versões exatas das bibliotecas (reprodutibilidade)
│
├── docs/
│   ├── README.md                                                # Apresentação prévia e tabela de pontuação da AV03
│   └── 01_AVALIACAO_AV03.pdf                                    # PDF oficial com as 20 questões
│
├── notebooks/
│   ├── README.md                                                # Apresentação prévia e instruções de execução
│   ├── AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb        # Notebook Google Colab com todas as 20 respostas
│   └── AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.py           # Script Python correspondente
│
├── data/
│   ├── README.md                                                # Dicionário de dados e auditoria da base
│   └── iris.csv                                                 # Dataset Iris (Fisher, 1936 / UCI)
│
├── models/
│   ├── README.md                                                # Apresentação dos modelos e código de inferência
│   ├── modelo_classificacao.joblib                              # Pipeline final de classificação salvo
│   ├── modelo_regressao.joblib                                  # Pipeline final de regressão salvo
│   └── metricas.json                                            # Métricas oficiais no conjunto de teste
│
├── graficos/
│   ├── README.md                                                # Galeria visual enumerada (Figura 3.1 a 19.1)
│   ├── fig_03_01_distribuicao_medidas.png
│   ├── ...                                                      # (33 gráficos em alta resolução organizados por aula)
│   └── fig_19_01_confianca_vs_acerto.png
│
└── questoes/
    ├── README.md                                                # Índice mestre das Questões 01 a 20
    ├── questao_01/README.md                                     # Questão 01: explicação + respostas + navegação
    ├── ...
    └── questao_20/README.md                                     # Questão 20: explicação + respostas + Canvas final
```

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Python 3
- **Manipulação e Análise de Dados:** `pandas`, `numpy`, `scipy`
- **Machine Learning:** `scikit-learn` (pipelines, pré-processamento, modelos supervisionados, agrupamento, PCA/t-SNE, métricas e validação cruzada)
- **Visualização de Dados:** `matplotlib`, `seaborn`
- **Persistência e Reprodutibilidade:** `joblib`, `json`, `requirements.txt`
- **Ambiente de Desenvolvimento:** Google Colab, Visual Studio Code e Git/GitHub

---

## ▶️ Instruções de Execução

### 1. Clonar o repositório e instalar dependências
```bash
git clone <URL_DO_SEU_REPOSITORIO_PUBLICO>
cd av03-ml-aplicado-iris
pip install -r requirements.txt
```

### 2. Executar o Notebook
- **No Google Colab:** abra [`notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb`](./notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) e clique em **Ambiente de execução > Executar tudo**.
- **Localmente:** execute `jupyter notebook notebooks/AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb`.

---

## ⚠️ Limitações e Boas Práticas

- **Tamanho da amostra:** A base possui 150 flores (apenas 30 no teste), o que gera um intervalo de confiança largo (`0,83` a `1,00`). Os resultados não devem ser generalizados para outras espécies ou regiões sem nova coleta e validação.
- **Sobreposição biológica:** *Versicolor* e *virginica* sobrepõem-se nas medidas; recomenda-se revisão humana para previsões com confiança `< 0,80`.
- **Ética e LGPD:** Dados puramente botânicos e públicos (Fisher, 1936 / UCI), sem informações pessoais.
