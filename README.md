# Over 2.5 vs the Bookmakers

Previsão de jogos de futebol com 3 ou mais golos (**Over 2.5**) através de redes neuronais (**MLP** e **LSTM**), **Regressão Logística** e **Gradient Boosting**, comparada com as *odds* implícitas do mercado e o respetivo retorno em apostas.

**Autores:** Alexandre Sousa (`a22405223`) e Gustavo Araújo (`a22405551`)

## O que o projeto faz

- Utiliza dados históricos de **9 campeonatos europeus** (**20 692 jogos**) provenientes de `football-data.co.uk`.
- Estima a probabilidade de um jogo terminar com 3 ou mais golos a partir da probabilidade implícita das *odds*, da forma recente das equipas (média dos últimos 5 jogos) e da liga.
- Aplica divisão cronológica estrita (**treino até 2023/24**, **validação em 2024/25** e **teste em 2025/26**) para evitar *data leakage*.
- Avalia e compara os modelos através de **log-loss**, **AUC** e **ROI** simulado nas apostas.

## Principais Conclusões

Nenhum modelo superou o mercado de forma consistente e relevante — não se encontrou evidência robusta de valor lucrativo sustentado face às *odds* das casas de apostas.

## Estrutura do Repositório

```text
├── data/
│   └── csv.zip            # Arquivo comprimido com os ficheiros CSV dos jogos
├── docs/
│   ├── Planeamento.pdf    # Documento de planeamento do projeto
│   └── Relatório.pdf      # Relatório final completo
├── notebooks/
│   └── notebook.ipynb     # Pipeline de preparação de dados, treino e avaliação
├── .gitignore
├── README.md
└── requirements.txt
