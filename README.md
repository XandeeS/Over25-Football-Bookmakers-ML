Over 2.5 vs the Bookmakers

Previsão de jogos de futebol com 3 ou mais golos (Over 2.5) com redes neuronais (MLP e LSTM), comparada com as odds do mercado, regressão logística e gradient boosting.

Autores: Alexandre Sousa (a22405223) e Gustavo Araújo (a22405551)

O que o projeto faz
Usa dados de 9 campeonatos europeus (20 692 jogos) de football-data.co.uk.
Prevê a probabilidade de um jogo terminar com 3 ou mais golos, a partir da probabilidade implícita das odds, da forma recente das equipas (média dos últimos 5 jogos) e da liga.
Divisão cronológica dos dados (treino até 2023/24, validação 2024/25, teste 2025/26), sem data leakage.
Compara os modelos por log-loss, AUC e ROI de apostas.

Conclusão: nenhum modelo superou o mercado de forma relevante; não encontrámos evidência robusta de valor nas apostas.

Como correr:
Fazer download do repositório.
Manter a pasta com os CSVs em formato .zip.
Colocar o .zip na mesma pasta que o notebook.
Abrir o notebook e correr as células por ordem.

projeto/

├── notebook.ipynb

└── csv.zip

└── Relatorio.pdf

└── Planeamento.pdf

Relatório

O relatório completo está em Relatório.pdf.

Nota

Foi usado o Claude como auxílio no código, revisão do relatório e referências. Contribuição: 50% de cada autor.
