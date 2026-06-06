# Análise Facial com DeepFace

## Descrição

Este projeto utiliza a biblioteca DeepFace para realizar análise facial em imagens contendo diferentes expressões emocionais. O objetivo é avaliar a capacidade do modelo em identificar emoções, estimar idade, reconhecer gênero e classificar etnia a partir de fotografias de uma mesma pessoa.

Foram utilizadas sete imagens representando as expressões de alegria, tristeza, raiva, medo, surpresa, nojo e neutralidade, permitindo analisar o desempenho e as limitações do modelo em tarefas de reconhecimento facial.

## Tecnologias Utilizadas

- Python
- DeepFace
- OpenCV
- Google Colab

## Funcionalidades

- Análise automática de imagens faciais;
- Estimativa de idade;
- Identificação de gênero;
- Classificação de etnia;
- Reconhecimento de emoções;
- Processamento de múltiplas imagens em sequência.


## Metodologia

O experimento foi realizado utilizando sete fotografias de uma mesma pessoa, cada uma representando uma emoção distinta. As imagens foram submetidas à análise por meio da função `DeepFace.analyze()`, responsável por identificar os atributos faciais e emocionais presentes em cada fotografia.

Os seguintes atributos foram avaliados:

- Idade estimada;
- Gênero;
- Etnia predominante;
- Emoção predominante.

## Resultados

O modelo apresentou consistência na identificação de gênero e etnia em todas as imagens analisadas. Em relação à idade, foram observadas variações entre as estimativas fornecidas pelo sistema. No reconhecimento emocional, algumas expressões foram corretamente identificadas, enquanto outras apresentaram classificações divergentes, evidenciando limitações do modelo para emoções com características faciais semelhantes.

## Como Executar

1. Instale as dependências:

```bash
pip install deepface opencv-python numpy
```

2. Execute o notebook ou script Python.

3. Faça o upload das imagens ou utilize imagens armazenadas no Google Drive.

4. Visualize os resultados gerados pelo DeepFace para cada fotografia analisada.

## Objetivo Acadêmico

Este projeto foi desenvolvido com fins acadêmicos para estudo e avaliação de técnicas de Visão Computacional e Inteligência Artificial aplicadas à análise facial, utilizando modelos de aprendizado profundo disponibilizados pela biblioteca DeepFace.
