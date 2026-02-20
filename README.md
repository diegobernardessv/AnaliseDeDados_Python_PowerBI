# 📊 Dashboard BI - Análise de Viabilidade de Máquinas Pesadas

> Dashboard interativo em Power BI para análise de investimento de R$ 3,12 milhões em máquinas pesadas, incluindo comparativo de compra vs. aluguel com payback calculado em 14,3 meses

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![DAX](https://img.shields.io/badge/DAX-15+-orange?style=for-the-badge)](https://dax.guide/)

---

## 🎯 Visão Geral

Projeto de Business Intelligence desenvolvido para análise de viabilidade da aquisição de 6 máquinas pesadas em uma usina de açúcar, com foco em:

- 💰 **Análise de Custos Operacionais 2025** (R$ 448k em 7 meses)
- 📈 **Monitoramento de Performance** (Meta: 95% de disponibilidade)
- 🔮 **Projeções Financeiras 2026** (R$ 768k projetado com crescimento 5%)
- ⚠️ **Identificação de Equipamentos Críticos** (Varredeira: 70,9%)
- 🏦 **Comparativo Compra vs. Aluguel** (Payback em 14,3 meses — economia de R$ 10 Mi em 5 anos)

---

## 📸 Preview do Dashboard

### Página 1: Visão Executiva
![Visão Executiva](screenshots/1_AnaliseViabilidade.png)

### Página 2: Detalhes por Equipamento
![Detalhes Equipamento](screenshots/2_DetalhesEquipamentos.png)

### Página 3: Disponibilidade Operacional
![Disponibilidade](screenshots/3_Disponibilidade.png)

### Página 4: Projeções e Cenários
![Projeções](screenshots/4_Projecoes.png)

### Página 5: Comparativo Compra x Aluguel
![Comparativo](screenshots/5_ComparativoPayback.png)

---

## 📊 Estrutura do Dashboard

### 📄 **Página 1: Visão Executiva**
**KPIs Principais:**
- Investimento Total: R$ 3,12 Mi
- Custo Operacional Médio: R$ 64k/mês
- Disponibilidade Geral: 88,1%
- Meta: 95%

**Visuais:**
- Evolução de Custos (3 categorias: Materiais, Serviços, Diesel)
- Composição dos Custos (Rosca)
- Gauge de Disponibilidade vs Meta

---

### 📄 **Página 2: Detalhes por Equipamento**
**Conteúdo:**
- Tabela completa da frota (6 equipamentos adquiridos)
- Custos mensais de Manutenção (Matriz detalhada)
- Consumo de Diesel mensal (Gráfico de colunas com litros e custo)
- Disponibilidade individual (Barras com linha de meta em 95%)

---

### 📄 **Página 3: Disponibilidade Operacional**
**Análise Detalhada:**
- Cards de Performance (Acima da meta, Gap, Melhor equipamento)
- Evolução mensal por equipamento (6 linhas)
- Indicador de Tendência (Crescimento: +6,26%)

**Insights:**
- 2 equipamentos acima da meta (Munck 98,6% e Ambulância 100%)
- Varredeira crítica: 70,9% (necessita ação imediata)
- Tendência positiva: 83,54% → 89,80% (ago → dez/2025)

---

### 📄 **Página 4: Projeções e Cenários**
**Análises Preditivas:**
- Base 2025: R$ 448 mil (Jun-Dez, 7 meses)
- Custo Médio Mensal: R$ 64 mil/mês (base)
- Projeção 2026: R$ 768 mil (12 meses com crescimento 5%)
- Evolução mensal: Jan R$ 64k → Dez R$ 67k
- Meta de disponibilidade: Atingir 95% em 7 meses (Jul/2026)
- Economia potencial: R$ 77 mil/ano (com otimização de 10%)

**Cenários Mensais:**
- 🟢 Otimista: R$ 58k/mês (-10%)
- 🔵 Realista: R$ 64-67k/mês (crescimento 5%)
- 🔴 Pessimista: R$ 74k/mês (+15%)

---

### 📄 **Página 5: Comparativo Compra x Aluguel**
**Análise de Payback:**
- Custo mensal de aluguel de mercado (6 equipamentos): R$ 282.890/mês
- Custo mensal pós-compra (operacional): R$ 64.040/mês
- Custo mensal amortizado (CapEx ÷ 60 meses + operacional): R$ 116.052/mês
- Economia mensal pós-payback: R$ 218.850/mês
- **Payback: 14,3 meses (Fevereiro/2027)**
- **Economia acumulada em 5 anos: R$ 10,0 Mi**

**Visuais:**
- Curva de Payback — cruzamento no Mês 14 (linha de referência pontilhada)
- Gráfico comparativo: Aluguel (R$ 283 Mil) vs Compra amortizada (R$ 116 Mil)
- Painel de insights finais com destaques por equipamento

---

## 🔍 Principais Insights

### 🏦 Payback & ROI
- **Payback em 14,3 meses** — retorno do investimento em Fev/2027
- **Compra custa 59% menos** que aluguel mesmo com CapEx amortizado em 5 anos
- **Melhor decisão individual:** Escavadeira R140 — payback em 6,5 meses
- **Economia em 5 anos:** R$ 10,0 Mi vs. continuar alugando

### 🚨 Crítico
- **Varredeira Volvo VM 220** com apenas **70,9%** de disponibilidade
- **24,1% abaixo da meta** → Requer ação imediata
- Paradoxo: é o ativo mais caro (R$ 910.800) e o de maior aluguel (R$ 79.890/mês)

### ✅ Destaque
- **Ambulância:** 100% de disponibilidade em todos os meses
- **Caminhão Munck:** 98,6% de disponibilidade — benchmark de excelência
- **Escavadeira R140:** 93,1% e tendência de alta → 100% em dez/2025

### 📈 Tendência Positiva
- Melhoria de **+6,26%** em 5 meses (ago→dez)
- De 83,54% para 89,80%
- Projeção: atingir 95% em **julho/2026** (mês 7)

### 💰 Financeiro
- Custo real 2025 (Jun-Dez): **R$ 448 mil** (7 meses)
- Custo médio mensal: **R$ 64.040/mês**
- Projeção 2026: **R$ 768 mil** (12 meses com crescimento 5%)
- Economia potencial: **R$ 77 mil/ano** (com otimização de 10%)

---

## 🛠️ Tecnologias Utilizadas

### Business Intelligence
- **Power BI Desktop** - Desenvolvimento do dashboard
- **DAX (Data Analysis Expressions)** - 15+ medidas calculadas
- **Power Query** - Transformação e modelagem de dados

### Análise de Dados
- **Python 3.12**
  - Pandas 3.0.0
  - Matplotlib 3.10.8
  - Seaborn 0.13.2
  - OpenPyXL 3.1.5

### Dados
- **Microsoft Excel** - 4 planilhas integradas
- **7 meses** de dados operacionais (Jun-Dez 2025)
- **6 equipamentos** monitorados + tabela de payback (60 meses)

---

## 📐 Medidas DAX Principais
```dax
// Custo Operacional Total (Jun-Dez 2025)
Custo_Op_Total = 
    SUM('Custo Manutenção'[Custo Materiais]) + 
    SUM('Custo Manutenção'[Custo Serviços]) + 
    SUM('Custo Diesel'[Custo Total/Mês])

// Custo Médio Mensal (base 2025)
Custo_Op_Medio = DIVIDE([Custo_Op_Total], 7, 0)

// Projeção 2026 com Crescimento 5%
// Tabela Projecao_2026 com valores mensais crescentes
// Jan: R$ 64.040 → Dez: R$ 66.997
// Total anual: R$ 768 mil

// Disponibilidade Geral
Disponibilidade_Geral = 
    DIVIDE(
        AVERAGE(Disponibilidade[Escavadeira]) +
        AVERAGE(Disponibilidade[Pá Carregadeira]) +
        AVERAGE(Disponibilidade[Varredeira]) +
        AVERAGE(Disponibilidade[Caminhão Munck]) +
        AVERAGE(Disponibilidade[Caminhão Pipa 1/2]),
        5
    )

// Gap para Meta
Gap_Meta = ([Disponibilidade_Geral] - 0.95) * 100

// Cenários
Cenario_Otimista = [Custo_Op_Medio] * 0.90
Cenario_Realista = [Custo_Op_Medio]
Cenario_Pessimista = [Custo_Op_Medio] * 1.15

// Payback — Custo Aluguel de Mercado (6 equipamentos)
Custo_Aluguel_Mensal = 282890.12

// Economia Mensal pós-Payback
Economia_Mensal = [Custo_Aluguel_Mensal] - [Custo_Op_Medio]

// Payback em meses
Payback_Meses = DIVIDE([Investimento_Total], [Economia_Mensal], 0)

// Custo amortizado (CapEx ÷ 60 meses + operacional)
Custo_Mensal_Amortizado = 
    [Custo_Op_Medio] + DIVIDE([Investimento_Total], 60, 0)

// Economia em 5 anos
Economia_5_Anos = ([Custo_Aluguel_Mensal] * 60) - 
                  ([Investimento_Total] + ([Custo_Op_Medio] * 60))
```

---

## 📊 Dados do Projeto

### Equipamentos Adquiridos
| # | Equipamento | Marca/Modelo | Valor Aquisição | Aluguel/mês | Payback Indiv. | Disponibilidade |
|---|-------------|--------------|-----------------|-------------|----------------|-----------------|
| 1 | Varredeira | Volvo VM 220 | R$ 910.800 | R$ 79.890 | 11,4 meses | **70,9%** ⚠️ |
| 2 | Pá Carregadeira | Caterpillar 924K | R$ 550.000 | R$ 55.000 | 10,0 meses | 88,0% |
| 3 | Caminhão Munck | Volkswagen 24250 | R$ 550.000 | R$ 26.000 | 21,2 meses | **98,6%** 🏆 |
| 4 | Escavadeira | Hyundai R140 LC-9SB | R$ 470.000 | R$ 72.000 | 6,5 meses | 93,1% |
| 5 | Caminhão Pipa | M. Benz Atego 1719 | R$ 339.890 | R$ 25.000 | 13,6 meses | 89,9% |
| 6 | Caminhão Pipa | Ford Cargo 1619 | R$ 300.000 | R$ 25.000 | 12,0 meses | — |
| **TOTAL** | | | **R$ 3.120.690** | **R$ 282.890/mês** | **14,3 meses** | **88,1%** |

### Composição de Custos (7 meses — Jun-Dez/2025)
- 🟢 **Materiais:** R$ 190.113 (42,41%)
- 🟠 **Diesel:** R$ 164.000 (36,54%)
- 🔵 **Serviços:** R$ 94.357 (21,05%)
- **TOTAL:** R$ 448.470 | **Média mensal:** R$ 64.040

### Análise de Payback
| Critério | Aluguel/mês | Compra/mês | Economia | Payback |
|----------|-------------|------------|----------|---------|
| Pós-payback (operacional) | R$ 282.890 | R$ 64.040 | R$ 218.850 | 14,3 meses |
| Conservador (CapEx amortizado 60 meses) | R$ 282.890 | R$ 116.052 | R$ 166.838 | — |
| **Economia total em 5 anos** | | | **R$ 10,0 Mi** | |

---

## 🎓 Habilidades Demonstradas

### Técnicas
- ✅ Modelagem de dados relacionais
- ✅ Criação de medidas DAX complexas (15+)
- ✅ Visualização de dados avançada
- ✅ Análise exploratória com Python
- ✅ Transformação de dados (Power Query)
- ✅ Construção de tabelas auxiliares via Editor Avançado

### Analíticas
- ✅ Análise de viabilidade financeira (CapEx)
- ✅ Cálculo de payback simples e amortizado
- ✅ KPIs operacionais de disponibilidade
- ✅ Projeções e análise de cenários
- ✅ Identificação de tendências
- ✅ Storytelling com dados

### Negócio
- ✅ Gestão de ativos (CapEx vs. OpEx)
- ✅ Análise comparativa compra vs. aluguel
- ✅ ROI e análise de retorno em 5 anos
- ✅ Indicadores de manutenção industrial

---

## 💡 Aprendizados

1. **Modelagem de dados é fundamental** — Relacionamentos bem estruturados facilitam análises complexas
2. **DAX é poderoso** — Medidas calculadas permitem análises que SQL puro não alcançaria
3. **Tabelas auxiliares desvinculadas** — A tabela de payback (60 linhas) sem relacionamento com o calendário foi essencial para a curva funcionar corretamente
4. **Contexto de negócio guia decisões técnicas** — Entender CapEx vs. OpEx mudou completamente o framing do dashboard de payback
5. **Iteração melhora o produto** — O critério amortizado (R$ 116k) é mais honesto que o pós-payback (R$ 64k) para comparações executivas

---

## 🔗 Contato

**Desenvolvido por:** Diego Bernardes Silva  
**Data:** Fevereiro de 2026  
**Ferramentas:** Power BI Desktop, Python, DAX, Excel  

**Portfolio:** [https://www.dbsolutions.dev.br/]  
**LinkedIn:** [https://www.linkedin.com/in/diegobernardessv/]  
**GitHub:** [https://github.com/diegobernardessv]  
**E-mail:** [diegobernardessv@gmail.com]

---

## 📝 Licença

Este projeto foi desenvolvido para fins educacionais e de portfólio.  
Dados sensíveis foram anonimizados/simulados quando necessário.

---

## ⭐ Destaques

- ✨ **5 páginas interativas** e navegáveis
- ✨ **25+ visuais customizados**
- ✨ **15+ medidas DAX**
- ✨ **R$ 3,12 Mi em ativos** analisados
- ✨ **Payback calculado em 14,3 meses** com curva de amortização completa
- ✨ **Economia de R$ 10 Mi** projetada em 5 anos vs. aluguel
- ✨ **Insights acionáveis** para tomada de decisão

---

**⚡ Dashboard completo demonstrando capacidade em Business Intelligence, desde coleta de dados até entrega de insights estratégicos — incluindo análise financeira de payback com critério conservador (CapEx amortizado) e projeções operacionais para 2026.**