# Telecom X - Análise de Churn

Este projeto tem como foco a visualização e o entendimento da evasão de clientes. O objetivo é transformar dados brutos em insights práticos sobre a retenção da base.

## Stack Técnica
- Pandas (Tratamento de Dados)
- Seaborn / Matplotlib (Visualização)
- Requests (Consumo de API)

## Fluxo do Pipeline
1. **Extração**: Coleta do JSON bruto via requisição HTTP.
2. **Normalização**: Tratamento de estruturas aninhadas para formato tabular.
3. **ETL**: Limpeza de dados nulos, renomeação de colunas e ajuste de tipos.
4. **Análise**: Cruzamento de variáveis para identificar padrões de saída.

## Como Executar
Instale as dependências necessárias:
```bash
pip install pandas seaborn matplotlib requests
```
Execute as células do notebook `TelecomX_Analise.ipynb`.

## Observações Principais
- **Contratos Mensais**: Representam a maior taxa de evasão, sendo o principal ponto de atenção.
- **Ticket Médio**: Mensalidades mais caras têm correlação direta com uma saída antecipada.
- **Tempo de Casa**: Os primeiros 12 meses são o período mais crítico para a retenção.
