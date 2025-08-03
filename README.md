# Telecom X – Parte 2: Prevendo Churn

## 📣 História do Desafio
Parabéns! 🎉 Você foi promovido após seu excelente desempenho na análise exploratória da evasão de clientes na Telecom X. Sua dedicação, clareza na comunicação dos dados e visão estratégica fizeram a diferença.

Agora, você foi convidado a integrar oficialmente a equipe de Machine Learning da empresa!

## 🎯 Missão
Sua nova missão é desenvolver modelos preditivos capazes de prever quais clientes têm maior chance de cancelar seus serviços.

A empresa quer antecipar o problema da evasão, e cabe a você construir um pipeline robusto para essa etapa inicial de modelagem.

## 🧠 Objetivos do Desafio
- Preparar os dados para a modelagem (tratamento, encoding, normalização).
- Realizar análise de correlação e seleção de variáveis.
- Treinar dois ou mais modelos de classificação.
- Avaliar o desempenho dos modelos com métricas.
- Interpretar os resultados, incluindo a importância das variáveis.
- Criar uma conclusão estratégica apontando os principais fatores que influenciam a evasão.

## 🧰 O que você vai praticar
- ✅ Pré-processamento de dados para Machine Learning
- ✅ Construção e avaliação de modelos preditivos
- ✅ Interpretação dos resultados e entrega de insights
- ✅ Comunicação técnica com foco estratégico

## 🚀 Você agora é: Analista de Machine Learning Júnior
A Telecom X está confiando na sua entrega para dar os próximos passos em direção a uma solução de inteligência preditiva eficaz. Boa sorte!

---

## Resumo do Projeto: Previsão de Churn na Telecom X

### 1. Objetivo  
Prever a evasão de clientes (churn) em uma empresa de telecom por meio de modelos de machine learning e identificar os principais fatores que influenciam esse comportamento.

### 2. Modelos aplicados  
- **Regressão Logística (com normalização):** Modelo simples e interpretável, sensível à escala dos dados.  
- **Random Forest (sem normalização):** Modelo robusto que captura relações não lineares, resistente a variáveis pouco informativas.

### 3. Desempenho dos modelos

| Métrica    | Regressão Logística | Random Forest   |
|------------|---------------------|-----------------|
| Acurácia   | 0.8428              | 0.8567 ✅       |
| Precisão   | 0.8402              | 0.8505 ✅       |
| Recall     | 0.8466              | 0.8653 ✅       |
| F1-score   | 0.8434              | 0.8579 ✅       |

*Conclusão:* O modelo Random Forest apresentou melhor desempenho em todas as métricas, com equilíbrio entre acertos positivos e negativos. Não houve sinais claros de overfitting ou underfitting.

### 4. Fatores que mais influenciam a evasão  
- **Regressão Logística:** Variáveis como *Cobrança_Total*, *Meses_de_contrato* e métodos de pagamento impactam diretamente a evasão. Coeficientes positivos aumentam a chance de evasão.  
- **Random Forest:** *Meses_de_contrato* e *Cobrança_Total* foram as variáveis mais relevantes, indicando que contratos mais curtos e gastos menores estão associados à evasão. Tipo de contrato e método de pagamento também são importantes.

### 5. Estratégias de retenção sugeridas  
- Fidelizar novos clientes com campanhas e bônus nos primeiros meses.  
- Monitorar clientes com baixo gasto para identificar insatisfação ou subutilização.  
- Oferecer incentivos para contratos longos com benefícios progressivos.  
- Reavaliar métodos de pagamento associados a maior evasão, oferecendo opções flexíveis.

### 6. Conclusão Geral  
Modelos preditivos são eficazes para entender padrões de evasão. Random Forest destacou variáveis críticas para construir estratégias de retenção mais eficazes.

---

## Tecnologias e Bibliotecas
- Python  
- Pandas  
- Scikit-learn  
- Matplotlib / Seaborn  
- Imbalanced-learn (SMOTE)  

---

## Como rodar  
1. Clone o repositório  
2. Instale as dependências necessárias (recomenda-se usar um ambiente virtual):  
