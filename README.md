# 📦 Análise de Suprimentos - Supply Chain Analytics

[![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://www.microsoft.com/excel)

## 🎯 Visão Geral

Análise descritiva dos dados de compras da EmpowerSupply que mapeia volumes, valores e performance de entregas por departamento, comprador e fornecedor. Fornece métricas de OTIF, identificação de padrões de cancelamento e distribuição de carga de trabalho utilizando Excel para suporte à tomada de decisão gerencial.

## 📋 **[Ver Relatório](reports/relatorio_suprimentos.pdf)**

> **Relatório analítico de suprimentos com insights sobre performance de pedidos, indicadores OTIF, análise de compradores e fornecedores, com identificação de padrões operacionais.**

## 🔍 Principais Análises Realizadas

### **Análises Gerais**

- Total de ordens de compra processadas
- Valor total (R$) dos pedidos realizados
- Quantidade de pedidos efetivados vs cancelados
- Identificação de pedidos com atraso na entrega
- Departamento com maior volume de solicitações

### **Análise de Compradores**

- Volume de pedidos por comprador
- Distribuição percentual de pedidos entre a equipe
- Taxa de cancelamentos e atrasos por comprador individual

### **Indicador OTIF (On Time In Full)**

- Percentual de entregas realizadas dentro do prazo
- Cálculo: (Pedidos entregues no prazo / Total de pedidos concluídos) × 100  
- KPI crítico para avaliação da performance logística
- Análise de pontualidade por departamento e fornecedor

### **Análise de Fornecedores**

- Performance dos fornecedores
- Identificação de fornecedores com alto índice de cancelamentos
- Análise de pontualidade de entrega por fornecedor

## 📁 Estrutura do Projeto

```text
supply_chain_analytics_excel/
│
├── reports/                         # Relatórios
│   ├── suprimentos_v1.xlsx
│   └── relatorio_suprimentos.pdf
│
├── docs/                            # Documentação
│   └── dicionario_dados.md
│
└── README.md
```

## 📚 Documentação e Recursos

| 📄 **Arquivo** | 📝 **Descrição** |
|----------------|------------------|
| [📊 Planilha de Análises](reports/suprimentos_v1.xlsx) | Base de dados + análises |
| [📋 Relatório](reports/relatorio_suprimentos.pdf) | Documento em PDF com as respostas |
| [📖 Dicionário de Dados](docs/dicionario_dados.md) | Especificações técnicas dos dados |
