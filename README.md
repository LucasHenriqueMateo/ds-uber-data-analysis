# Uber Data Analysis 🚗

Este projeto realiza uma análise exploratória (EDA) sobre o conjunto de dados "My Uber Drives - 2016", focando em compreender os padrões de viagens, propósitos, distâncias percorridas e estimativas de economia financeira para uso corporativo.

## 📋 Descrição do Projeto
O notebook `uber-data-analysis.ipynb` processa registros de viagens de Uber realizadas em 2016, permitindo visualizar o comportamento do usuário ao longo do ano. A análise cobre desde a frequência semanal de corridas até o cálculo de potenciais deduções fiscais baseadas em milhas percorridas a trabalho.

## 🌍 Contexto
O dataset contém detalhes de 1.155 viagens, incluindo datas de início/fim, locais, distância em milhas e propósito (ex: Reunião, Refeição, Aeroporto). Os dados abrangem viagens nos EUA, Sri Lanka e Paquistão.

## 🎯 Objetivo
- Limpar e preparar os dados para análise (tratamento de linhas de totalização e conversão de datas).
- Analisar a distribuição de distâncias das viagens.
- Identificar os propósitos mais comuns de viagens (Negócios vs. Pessoal).
- Examinar a frequência temporal das corridas (sazonalidade semanal/mensal).
- Estimar economias fiscais baseadas em viagens corporativas.

## 🚀 Fluxo de Trabalho
1.  **Aquisição de Dados**: Download do dataset `zusmani/uberdrives` via Kaggle API e extração.
2.  **Limpeza de Dados**:
    - Remoção da última linha (que continha totais agregados incorretos).
    - Conversão da coluna `START_DATE*` para o formato `datetime`.
    - Análise de valores nulos, especialmente na coluna `PURPOSE*`.
3.  **Análise Exploratória (EDA)**:
    - **Propósito**: Gráficos de contagem para categorias de viagem (Reuniões e Refeições lideram).
    - **Distância**: Histograma da distribuição de milhas e identificação de outliers (viagem máxima de 310 milhas).
    - **Temporal**: Análise de séries temporais mostrando picos de atividade em fevereiro e finais de ano.
    - **Financeiro**: Cálculo de economia de impostos estimada (~$1.596) para milhas de negócios.

## 🛠️ Técnicas e Bibliotecas Utilizadas
- **Python**: Linguagem principal.
- **Pandas**: Manipulação de DataFrames, resampling de séries temporais e limpeza.
- **Matplotlib & Seaborn**: Visualização de dados (gráficos de barras, histogramas, linhas).
- **Kaggle API**: Automação do download de dados.

## 📈 Principais Resultados
- **Média de Viagem**: Aprox. 10.57 milhas.
- **Picos de Uso**: Meses de Fevereiro, Agosto, Setembro e Novembro apresentaram maior atividade.
- **Impacto Financeiro**: Estimativa de economia fiscal de **$1.596,73** baseada em viagens de negócios.
- **Propósitos**: A maioria das viagens foi destinada a "Meetings" (Reuniões) e "Meals/Entertainment".

## 💻 Como executar o notebook
1.  Tenha o Python instalado em seu ambiente.
2.  Instale as dependências:
    ```bash
    pip install -r requirements.txt
    ```
3.  **Configuração do Kaggle**: Certifique-se de ter o arquivo `kaggle.json` configurado para baixar o dataset automaticamente, ou baixe o arquivo `uberdrives.zip` manualmente e coloque na pasta do projeto.
4.  Execute o notebook `uber-data-analysis.ipynb` célula a célula.