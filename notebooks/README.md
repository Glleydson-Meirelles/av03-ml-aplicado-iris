[🏠 Voltar ao README Principal](../README.md) | [📑 Índice de Questões](../questoes/README.md) | [📊 Galeria de Gráficos](../graficos/README.md)

---

# 💻 Notebooks e Código-Fonte (Colab com Respostas Preenchidas)

Esta pasta contém o projeto executável completo das **Aulas 1 a 20** com a base **Iris**, já preenchido com todas as **20 questões respondidas** (células de texto após cada aula), nos formatos `.ipynb` (Google Colab / Jupyter Notebook) e `.py` (script Python exportado).

## 🔗 Acesso Rápido aos Arquivos

| Arquivo | Formato | Descrição | Link Direto |
|---|---|---|---|
| `AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` | Jupyter / Colab | Notebook completo estruturado em 161 células (81 Markdown + 80 Código) com todas as 20 respostas preenchidas | [📓 Abrir Notebook (`.ipynb`)](./AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb) |
| `AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.py` | Script Python | Versão em script `.py` exportada do Google Colab com código e respostas comentadas | [🐍 Abrir Script (`.py`)](./AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.py) |

---

## ▶️ Como Executar

### Opção 1 — Google Colab (Recomendado)
1. Baixe ou abra o arquivo [`AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb`](./AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb).
2. Acesse [Google Colab](https://colab.research.google.com) → **Arquivo > Fazer upload de notebook** (ou abra diretamente pela aba **GitHub** informando a URL deste repositório).
3. Execute as células em ordem: **Ambiente de execução > Executar tudo**.
4. A semente fixa `SEED = 42` garante a reprodução exata de todas as tabelas, gráficos e métricas.

### Opção 2 — Ambiente Local (VS Code / Jupyter)
```bash
pip install -r ../requirements.txt
jupyter notebook AV03_ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb
```

---

## 🗺️ Mapa de Execução do Notebook

| Aulas | Fase do Projeto | Principais Técnicas |
|---|---|---|
| 1 | Abertura | Ciclo de ML, tipos de problema, regra manual × árvore |
| 2 | Fase 1: Problema | Canvas de projeto, vazamento de dados (*data leakage*), metas |
| 3 | Fase 2: Dados | Dicionário de dados, EDA, correlação, procedência UCI × scikit-learn |
| 4 e 5 | Fase 3: Pré-processamento | Faltantes, duplicadas, outliers (IQR), escalonadores, *one-hot*, `Pipeline` |
| 6 a 10 | Fase 4: Supervisionado | Regressão Linear, Logística, k-NN, Árvore, Random Forest, SVM, base Wine |
| 11 a 13 | Fase 5: Avaliação | Matriz de confusão, ROC/AUC, custo, CV 5×3, Ridge/Lasso, Teste final |
| 14 a 17 | Não Supervisionado | K-Means do zero, silhueta, Hierárquico, DBSCAN, PCA, t-SNE |
| 18 a 20 | Fase 6: Comunicação | Reprodutibilidade, artefatos, interpretabilidade, confiança, Canvas final |
