# Sistema de Recomendação de Filmes com SVD

Projeto desenvolvido para a disciplina de Métodos Numéricos, com o objetivo de aplicar técnicas de decomposição matricial na construção de um sistema de recomendação de filmes.

## Objetivo

Utilizar a Decomposição em Valores Singulares (SVD) para identificar padrões latentes de preferência dos usuários, estimar avaliações desconhecidas e gerar recomendações personalizadas.

## Base de dados

Foi utilizada a base MovieLens 100K, disponibilizada pelo GroupLens Research:

- 100.000 avaliações;
- 943 usuários;
- 1.682 filmes;
- Avaliações de 1 a 5;
- 80.000 avaliações de treinamento;
- 20.000 avaliações de teste.

## Metodologia

- Construção da matriz usuário-item;
- Tratamento das avaliações ausentes;
- Centralização pela média individual;
- Decomposição em Valores Singulares;
- Aproximação matricial de baixo posto;
- Análise dos valores singulares;
- Energia matricial acumulada;
- Erro de aproximação pela norma de Frobenius;
- Avaliação experimental de diferentes valores de k;
- Geração de recomendações personalizadas.

## Resultados

Foram avaliadas configurações com 2, 5, 10, 20, 50 e 100 valores singulares. A configuração com k = 10 apresentou o menor RMSE no conjunto de validação entre as alternativas investigadas.

| Modelo | MAE | RMSE |
|---|---:|---:|
| Média do usuário | 0,8501 | 1,0628 |
| SVD com k = 20 | 0,8059 | 1,0169 |
| SVD com k = 10 | 0,8057 | 1,0167 |

O modelo selecionado apresentou uma redução de 5,21% no MAE e de 4,33% no RMSE em relação à média individual dos usuários.

Também foi possível reduzir pela metade a quantidade de componentes utilizados em relação à implementação original, mantendo praticamente a mesma qualidade das previsões.

## Estrutura do projeto

- `recomendacao_svd.ipynb`: implementação completa, análises matemáticas e experimentos.
- `recomendacao_svd.py`: implementação original utilizando k = 20.
- `relatorio.pdf`: relatório acadêmico do projeto.
- `requirements.txt`: dependências necessárias.

## Execução

O notebook pode ser executado diretamente no Google Colab. A base de dados é obtida automaticamente durante a execução.

## Tecnologias utilizadas

- Python
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Limitações

O método apresenta limitações relacionadas à esparsidade matricial, ao preenchimento das avaliações ausentes e à ausência de histórico de novos usuários e filmes. As métricas MAE e RMSE avaliam a previsão das notas, e não diretamente a qualidade do ranking.

## Referências

- [Build a Recommendation Engine With Collaborative Filtering — Real Python](https://realpython.com/build-recommendation-engine-collaborative-filtering/)
- [Singular Value Decomposition — Machine Learning Plus](https://machinelearningplus.com/linear-algebra/singular-value-decomposition/)
- [Building Recommendation Engines in Python — DataCamp](https://www.datacamp.com/courses/building-recommendation-engines-in-python)
- [MovieLens 100K — GroupLens](https://grouplens.org/datasets/movielens/100k/)
- [NumPy — Singular Value Decomposition](https://numpy.org/doc/stable/reference/generated/numpy.linalg.svd.html)
- [Matrix Factorization Techniques for Recommender Systems](https://doi.org/10.1109/MC.2009.263)