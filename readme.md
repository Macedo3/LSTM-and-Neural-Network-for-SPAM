# Detecção de SPAM com Redes Neurais

Este projeto implementa e compara dois modelos de aprendizado profundo para detecção de mensagens de SPAM: um modelo LSTM utilizando embeddings GloVe e um modelo CNN baseado em vetorização TF-IDF.

## Índice

1. [Visão Geral](#visão-geral)
2. [Dataset](#dataset)
3. [Requisitos](#requisitos)
4. [Estrutura do Projeto](#estrutura-do-projeto)
5. [Metodologia](#metodologia)
6. [Modelos](#modelos)
7. [Resultados](#resultados)
8. [Conclusões](#conclusões)
9. [Trabalhos Futuros](#trabalhos-futuros)

## Visão Geral

O objetivo deste projeto é desenvolver classificadores eficientes para diferenciar mensagens legítimas (HAM) de mensagens não solicitadas (SPAM). Utiliza-se técnicas avançadas de processamento de linguagem natural e aprendizado profundo para atingir alta precisão na detecção.

## Dataset

O projeto utiliza o dataset de SMS Spam Collection do Kaggle, contendo mensagens rotuladas como SPAM ou HAM (não-spam). O dataset apresenta um desbalanceamento natural, com uma proporção maior de mensagens HAM em relação a mensagens SPAM, refletindo cenários reais.

## Requisitos

Para executar este projeto, são necessárias as seguintes bibliotecas:

```
pandas
numpy
matplotlib
seaborn
nltk
scikit-learn
tensorflow
gensim
```

## Estrutura do Projeto

- `main.ipynb`: Notebook Jupyter principal contendo todo o código do projeto
- `spam.csv`: Dataset com mensagens rotuladas como SPAM ou HAM
- `readme.md`: Documentação do projeto

## Metodologia

O projeto segue as seguintes etapas:

1. **Carregamento e Exploração do Dataset**
   - Análise da distribuição de classes
   - Estatísticas do comprimento das mensagens
   - Análise de frequência de palavras

2. **Pré-processamento do Texto**
   - Conversão para minúsculas
   - Remoção de URLs, números e pontuações
   - Tokenização
   - Remoção de stopwords
   - Lematização

3. **Vetorização**
   - Modelo LSTM: Embeddings pré-treinados GloVe (100 dimensões)
   - Modelo CNN: Vetorização TF-IDF

4. **Treinamento dos Modelos**
   - Divisão em conjuntos de treinamento e teste (80%/20%)
   - Utilização de early stopping para evitar overfitting
   - Arquiteturas otimizadas para cada abordagem

5. **Avaliação e Comparação**
   - Métricas de desempenho: acurácia, precisão, recall, F1-score
   - Análise de matrizes de confusão
   - Comparação visual entre os modelos

## Modelos

### Modelo LSTM com GloVe

Este modelo utiliza uma arquitetura de rede neural recorrente com:
- Camada de embedding usando vetores GloVe pré-treinados
- Camadas LSTM bidirecionais para capturar contexto em ambas as direções
- Camadas de dropout para regularização
- Camadas densas para classificação final

### Modelo CNN com TF-IDF

Este modelo utiliza uma arquitetura de rede neural convolucional com:
- Vetorização TF-IDF para representação de texto
- Camadas convolucionais 1D para extração de características
- Camadas de pooling para redução de dimensionalidade
- Camadas densas para classificação final

## Resultados

Ambos os modelos alcançaram excelentes resultados na classificação de mensagens, com acurácia superior a 80%. 

O notebook apresenta uma análise detalhada das métricas de desempenho, incluindo:
- Acurácia global
- Precisão e recall para mensagens de SPAM
- F1-score para ambas as classes
- Visualização das matrizes de confusão

## Conclusões

- A análise exploratória revelou diferenças significativas entre mensagens SPAM e HAM em termos de comprimento e vocabulário
- O pré-processamento de texto foi fundamental para melhorar o desempenho dos modelos
- A vetorização GloVe com LSTM demonstrou capacidade de capturar relações semânticas entre palavras
- A abordagem CNN com TF-IDF mostrou-se computacionalmente eficiente e eficaz na identificação de padrões locais

## Trabalhos Futuros

- Experimentar com outros modelos de embeddings (Word2Vec, FastText, BERT)
- Aplicar técnicas de data augmentation para lidar com o desbalanceamento de classes
- Testar diferentes arquiteturas de redes neurais e hiperparâmetros
- Implementar um sistema de votação combinando os resultados de múltiplos modelos

---

Desenvolvido como parte de um projeto de aprendizado de máquina para detecção de SPAM usando técnicas de processamento de linguagem natural e aprendizado profundo.
