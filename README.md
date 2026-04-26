# Telco-Customer-Churn
Análise de Churn de Clientes — Telecom

**##Contexto do Problema
**
Empresas de telecom enfrentam desafios constantes relacionados à retenção de clientes.
O churn (cancelamento) impacta diretamente a receita e o crescimento do negócio.
Este projeto tem como objetivo analisar os fatores que influenciam o cancelamento de clientes e propor ações para redução do churn.

**##Objetivos
**
Identificar os principais fatores que levam ao churn
Analisar o comportamento dos clientes ao longo do tempo
Segmentar clientes por nível de risco
Propor estratégias de retenção baseadas em dados

**##Base de Dados
**
Dataset: Telco Customer Churn (Kaggle)
Total de registros: 7043 clientes
Principais variáveis:
Tempo de relacionamento (tenure)
Tipo de contrato (Contract)
Valor mensal (MonthlyCharges)
Serviços adicionais
Variável alvo: Churn

**##Tecnologias Utilizadas
**
Python
Pandas
Seaborn / Matplotlib
Jupyter Notebook


**##Etapas da Análise
**
1. Limpeza de Dados
Conversão da coluna TotalCharges para tipo numérico
Tratamento de valores nulos
Padronização dos dados
2. Análise Exploratória (EDA)
Distribuição do churn
Análise por tipo de contrato
Análise por tempo de cliente (tenure)
Visualização de padrões de cancelamento
3. Feature Engineering
Criação de grupos de tempo de cliente (tenure_group)
Segmentação para análise comportamental
4. Análise de Fatores de Churn
Avaliação do impacto de variáveis como:
Tipo de contrato
Tempo de relacionamento
Serviços adicionais
Cruzamento de variáveis (tenure + contrato)

**##Principais Insights
**
Clientes com até 12 meses de relacionamento apresentam maior taxa de churn
Contratos mês a mês possuem significativamente mais cancelamentos
Contratos de longo prazo reduzem drasticamente o churn
Clientes antigos ainda apresentam risco elevado quando possuem contratos mensais
Aproximadamente 28% da base foi identificada como alto risco

**##Segmentação de Risco
**
Alto risco: clientes com até 12 meses e contrato mensal
Médio risco: clientes intermediários com contrato mensal
Baixo risco: clientes com contratos de longo prazo

**##Recomendações de Negócio
**
Implementar estratégias de onboarding para novos clientes
Criar incentivos para migração para contratos de longo prazo
Desenvolver programas de fidelização baseados no tempo de relacionamento
Monitorar clientes com alto risco e atuar preventivamente

**##Conclusão
**
A análise demonstrou que o churn está fortemente relacionado ao tempo de relacionamento e ao tipo de contrato.
A adoção de estratégias direcionadas para clientes novos e contratos mensais pode reduzir significativamente o cancelamento.
