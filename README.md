# Projeto de Teste A/B: Análise de Sistema de Recomendação

## 📄 Descrição
Este projeto analisa os resultados de um teste A/B conduzido para avaliar a eficácia de um novo sistema de recomendação em um site de e-commerce. O objetivo principal era determinar se a nova funcionalidade aumentava a conversão dos usuários ao longo do funil de compras.

---

## 🎯 Objetivos do Estudo
- Avaliar se o sistema de recomendação melhorado aumentou a conversão.
- Analisar as taxas de conversão em cada etapa do funil: `product_page` → `product_cart` → `purchase`.
- Verificar se o novo sistema atingiu a meta de um aumento de pelo menos 10% em cada etapa.

---

## 🛠️ Tecnologias Utilizadas
- **Python** para análise de dados.
- **Pandas** para manipulação e limpeza dos dados.
- **Matplotlib**, **Seaborn** e **Plotly** para visualização de dados e criação dos funis de conversão.
- **Statsmodels** para a realização do Teste-Z para proporções.

---

## 🔬 Metodologia
1.  **Carregamento e Limpeza:** Os dados foram carregados de múltiplos arquivos CSV e limpos para garantir a consistência, removendo inconsistências e filtrando os dados para o período e público corretos do teste.
2.  **Análise Exploratória (EDA):** Foi construído e visualizado o funil de conversão para ambos os grupos (A e B) para entender o comportamento geral dos usuários.
3.  **Teste de Hipóteses:** Um **Teste-Z para proporções** foi aplicado em cada etapa do funil para determinar se as diferenças observadas entre os grupos eram estatisticamente significativas.

---

## 📊 Principais Conclusões
- O novo sistema de recomendação (Grupo B) apresentou um **desempenho inferior** ao sistema de controle (Grupo A) nas etapas de `product_page` e `purchase`.
- A diferença nas taxas de conversão foi **estatisticamente significativa**, indicando que a nova feature prejudicou a jornada do usuário.
- Foi identificada uma anomalia nos dados (taxa de compra maior que a de adição ao carrinho), sugerindo uma falha no sistema de rastreamento de eventos.

**Recomendação Final:** Não implementar o novo sistema de recomendação e investigar a inconsistência no rastreamento de dados.
