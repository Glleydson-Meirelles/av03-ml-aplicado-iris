[🏠 Voltar ao README Principal](../README.md) | [📝 Ver Questão 13 (Teste Final)](../questoes/questao_13/README.md) | [📝 Ver Questão 18 (Reprodutibilidade)](../questoes/questao_18/README.md)

---

# 🤖 Modelos Treinados e Métricas Finais

Esta pasta contém os artefatos finais exportados na **Aula 18** (Célula 18.2), prontos para reprodução e inferência direta, contendo os *pipelines* completos (imputação + escalonamento + codificação + estimador final) treinados nas 120 flores de desenvolvimento (`SEED = 42`).

## 🔗 Acesso Rápido aos Arquivos

| Arquivo | Função | Link Direto |
|---|---|---|
| `modelo_classificacao.joblib` | Pipeline final de classificação (**Regressão logística**) | [📦 Baixar `modelo_classificacao.joblib`](./modelo_classificacao.joblib) |
| `modelo_regressao.joblib` | Pipeline final de regressão (**Regressão linear**) | [📦 Baixar `modelo_regressao.joblib`](./modelo_regressao.joblib) |
| `metricas.json` | Registro JSON das métricas oficiais no conjunto de teste (30 flores) | [📋 Visualizar `metricas.json`](./metricas.json) |

---

## 🎯 Resultados Oficiais no Conjunto de Teste (30 flores inéditas)

| Tarefa | Modelo Escolhido | Métrica | Resultado no Teste | Meta (Canvas) | Status |
|---|---|---|---:|---:|:---:|
| Classificação (Espécie) | Regressão logística | Acurácia | **0.933** (IC 95%: 0.83 a 1.00) | $\ge 0,930$ | ✅ Atingida |
| Classificação (Espécie) | Regressão logística | Menor recall por espécie | **0.900** | $\ge 0,900$ | ✅ Atingida |
| Regressão (`comp_petala`) | Regressão linear | $R^2$ | **0.970** (MAE = 0.23 cm) | $\ge 0,900$ | ✅ Atingida |

---

## 🧪 Exemplo de Uso (Inferência em Python)

```python
import joblib
import pandas as pd

# Carregar o pipeline completo de classificação (já inclui StandardScaler)
clf = joblib.load("models/modelo_classificacao.joblib")

nova_flor = pd.DataFrame([{
    "comp_sepala": 5.1,
    "larg_sepala": 3.5,
    "comp_petala": 1.4,
    "larg_petala": 0.2
}])

especie_prevista = clf.predict(nova_flor)[0]
confianca = clf.predict_proba(nova_flor).max()
print(f"Espécie prevista: {especie_prevista} (confiança: {confianca:.1%})")
```
