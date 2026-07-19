# Metricas de Distancia e Classificação

## Descrição

Treinamento #4 da disciplina PCO213 — exercicios sobre metricas de distancia (Minkowski, Manhattan, Euclidiana, Chebyshev), suas propriedades matematicas e aplicação em algoritmos de classificação com scikit-learn.

**Categoria:** Algoritmos / Machine Learning · **Complexidade:** Média

## Objetivo

Explorar as principais metricas de distancia utilizadas em Machine Learning, suas propriedades formais (metrica vs. pseudometrica) e seu impacto em algoritmos de classificação baseados em distancia.

## Funcionalidades

- Calculo e visualização de distancias de Minkowski (Manhattan, Euclidiana, Chebyshev)
- Demonstracao das propriedades formais de uma metrica
- Aplicação em classificação com datasets classicos (Iris, Wine, 20 Newsgroups)
- Validacao cruzada estratificada (StratifiedKFold) e metricas de avaliação (F1, matriz de confusao)

## Tecnologias

- **scikit-learn**
- **numpy**
- **pandas**
- **matplotlib**

## Estrutura do repositório

```
distance-metrics-classification-exercises/
├── metricas_distancia_classificacao.ipynb
├── requirements.txt
├── LICENSE
├── .gitignore
└── README.md
```

## Dados externos

Datasets padrao do scikit-learn: Iris, Wine e 20 Newsgroups (carregados automaticamente via `sklearn.datasets`).

## Como executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/Igorgaah/distance-metrics-classification-exercises.git
   cd distance-metrics-classification-exercises
   ```
2. (Opcional, recomendado) Crie um ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```
3. Instale as dependências (veja seção **Instalação**).
4. Abra o notebook com Jupyter ou Google Colab e execute as células em ordem.

## Instalação

```bash
pip install -r requirements.txt
```

## Exemplo de utilização

Execute as células seguindo a numeracao dos exercicios (Exercicio 1 em diante), descritos nas células markdown.

## Fluxo do projeto

1. Importacao de bibliotecas e datasets
2. Exercicio 1 - metricas de distancia e bolas unitarias
3. Exercicios seguintes - aplicação em classificação
4. Avaliação com validacao cruzada e metricas de desempenho

## Resultados

Visualizacoes das bolas unitarias para diferentes valores de p (Minkowski), calculos manuais de distancia e metricas de classificação (acuracia, F1, matriz de confusao) nos datasets utilizados.

## Melhorias futuras

- Comparar sistematicamente o impacto da metrica de distancia no desempenho do k-NN
- Adicionar normalização/padronizacao como etapa de pré-processamento explicita
- Testar em datasets de maior dimensionalidade

## Autor

**Igor Rafael Marcelo Morais**
GitHub: [@Igorgaah](https://github.com/Igorgaah)
