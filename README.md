# 📊 TelecomX - Análise de Evasão de Clientes

Este projeto consiste em uma análise de dados da empresa fictícia **TelecomX**, com foco em entender os fatores que influenciam a **evasão de clientes (churn)**. O objetivo é identificar padrões de comportamento, variáveis relevantes para a saída de clientes e construir **modelos preditivos** capazes de antecipar a evasão com base nos dados históricos.

---

## 🔍 Objetivo

- Identificar variáveis associadas à evasão
- Prever quais clientes têm maior propensão a cancelar o serviço
- Apoiar decisões estratégicas de retenção

---

## 🧩 Etapas da Análise

1. **Exploração e limpeza dos dados**
   - Tratamento de valores ausentes
   - Eliminação de colunas irrelevantes
   - Normalização de variáveis

2. **Engenharia de atributos**
   - Criação da variável `Contas_Diarias`
   - Conversão de dados categóricos
   - Análise estatística descritiva

3. **Análise exploratória**
   - Visualização de churn vs variáveis como `TotalGasto`, `TempoContrato`
   - Verificação de desequilíbrio entre classes
   - Matriz de correlação

4. **Modelagem preditiva**
   - Regressão Logística (com dados normalizados)
   - Random Forest (sem normalização)
   - Avaliação com métricas de classificação (accuracy, precision, recall, f1-score)

5. **Análise de importância das variáveis**
   - Identificação dos fatores mais relevantes para a evasão

---

## 🤖 Modelos Utilizados

| Modelo                | Acurácia | Observações                             |
|----------------------|----------|------------------------------------------|
| Regressão Logística  | 79%      | Precisa de normalização dos dados        |
| Random Forest        | 83%      | Robusto e com boa interpretação de variáveis |

> *Obs: as métricas completas estão no notebook.*

---

## 📈 Principais Fatores Identificados

- **Tempo de Contrato**: quanto menor, maior a chance de churn.
- **Total Gasto**: clientes com gastos intermediários apresentaram mais evasão.
- **Suporte Técnico**: usuários com mais solicitações tendem a sair mais.
- **Fatura Eletrônica**: usuários com fatura digital apresentaram maior retenção.

---

## 💡 Conclusão

A análise permitiu identificar **perfis de clientes com alto risco de evasão**, o que possibilita a criação de **ações estratégicas de retenção** e melhorias nos serviços da TelecomX. Os modelos preditivos implementados podem ser integrados a sistemas internos para monitoramento contínuo.

---

## 🛠️ Tecnologias Utilizadas

- Python
- Pandas, NumPy, Seaborn, Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📁 Arquivos

- `TelecomX_Tratado.csv` – Dados tratados e prontos para modelagem
- `notebook.ipynb` – Caderno com a análise completa e construção dos modelos
- `TelecomX_Data.json` – Fonte original de dados (crua)

---

## 👨‍💻 Autor

**Estanislau Neto**  
Especialista em TI | Bacharel em Engenharia de Software  
Estudante em Ciência de Dados e Machine Learning

[LinkedIn](https://www.linkedin.com/in/estanislauneto/) | [GitHub](https://github.com/netoestanislau)

---

⭐️ *Se este projeto te ajudou, dê uma estrela!*
