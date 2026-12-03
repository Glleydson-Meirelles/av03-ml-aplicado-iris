[🏠 Voltar ao README Principal](../README.md) | [📝 Ver Questão 03 (EDA)](../questoes/questao_03/README.md) | [💻 Notebook Colab](../notebooks/README.md)

---

# 🗃️ Base de Dados — `iris.csv`

Esta pasta armazena a base de dados original utilizada ao longo das 20 aulas do projeto **Machine Learning Aplicado**.

## 🔗 Acesso Rápido

| Arquivo | Registros | Colunas | Descrição | Link Direto |
|---|---:|---:|---|---|
| `iris.csv` | 150 flores | 5 | Medidas físicas em cm (sépala e pétala) de 3 espécies de íris (50 de cada) | [📊 Visualizar `iris.csv`](./iris.csv) |

---

## 📖 Dicionário de Dados

| Coluna (no CSV) | Nome no Notebook | Descrição | Tipo | Unidade | Ausentes | Mínimo | Máximo |
|---|---|---|---|---|---:|---:|---:|
| `sepal length` | `comp_sepala` | Comprimento da sépala | `float64` | cm | 0 | 4,3 | 7,9 |
| `sepal width` | `larg_sepala` | Largura da sépala | `float64` | cm | 0 | 2,0 | 4,4 |
| `petal length` | `comp_petala` | Comprimento da pétala | `float64` | cm | 0 | 1,0 | 6,9 |
| `petal width` | `larg_petala` | Largura da pétala | `float64` | cm | 0 | 0,1 | 2,5 |
| `class` | `especie` | Espécie da flor (*setosa*, *versicolor*, *virginica*) | `object` | categoria | 0 | — | — |

---

## 📌 Procedência e Auditoria de Qualidade

- **Fonte:** FISHER, R. A. *The use of multiple measurements in taxonomic problems*. Annals of Eugenics, 1936. Cópia do **UCI Machine Learning Repository**.
- **Privacidade (LGPD):** Base pública de medições botânicas — não contém dados pessoais.
- **Divergência documentada (Aula 3):** Em comparação com o `load_iris()` do scikit-learn, há 2 linhas diferentes (linhas 36 e 39 do CSV) relativas a correções históricas registradas na documentação do UCI. O projeto mantém a cópia original do UCI intacta e documentada.
- **Duplicadas e Outliers (Aula 4):** 3 linhas duplicadas e 4 candidatos a *outlier* em `larg_sepala` (critério IQR) foram **mantidos** por representarem observações físicas naturais legítimas.
