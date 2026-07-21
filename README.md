# Detecção de Anomalias em Sistemas de Controle Industrial utilizando Aprendizado de Máquina

## Descrição

Este projeto foi desenvolvido como trabalho final da disciplina de Aprendizado de Máquina e tem como objetivo aplicar técnicas de aprendizado de máquina para detectar anomalias em Sistemas de Controle Industrial (Industrial Control Systems - ICS).

Foram implementados e comparados dois modelos de detecção de anomalias:

- Isolation Forest
- Autoencoder

Além da comparação entre os modelos, o projeto avalia o desempenho da execução sequencial e paralela das predições, analisando o ganho computacional obtido com processamento paralelo.

---

# Estrutura do Projeto

```
Projeto/
│
├── Projeto_Final.ipynb        # Notebook principal
├── train.csv                  # Dados de treinamento
├── test.csv                   # Dados de teste
├── labels.csv                 # Rótulos das anomalias
├── README.md                  # Este arquivo
└── requirements.txt           # Dependências (opcional)
```

---

# Requisitos

- Python 3.10 ou superior
- Jupyter Notebook ou JupyterLab

Sistema operacional compatível:

- Windows
- Linux
- macOS

---

# Instalação

Recomenda-se criar um ambiente virtual antes da instalação das dependências.

## Windows

```bash
python -m venv venv

venv\Scripts\activate
```

## Linux / macOS

```bash
python3 -m venv venv

source venv/bin/activate
```

---

# Instalação das Dependências

Caso exista um arquivo `requirements.txt`, execute:

```bash
pip install -r requirements.txt
```

Caso contrário, instale manualmente as bibliotecas utilizadas:

```bash
pip install pandas
pip install numpy
pip install matplotlib
pip install seaborn
pip install scikit-learn
pip install tensorflow
pip install notebook
```

---

# Execução

Após instalar todas as dependências, inicie o Jupyter Notebook.

```bash
jupyter notebook
```

ou

```bash
jupyter lab
```

Abra o arquivo

```
Projeto_Final.ipynb
```

e execute todas as células na ordem em que aparecem.

Também é possível utilizar a opção:

```
Kernel → Restart & Run All
```

para executar automaticamente todo o notebook.

---

# Base de Dados

O notebook utiliza o conjunto de dados **HAI Security Dataset**.

Os arquivos devem estar organizados conforme a estrutura apresentada anteriormente.

Caso estejam em outro diretório, atualize os caminhos dos arquivos nas células de carregamento dos dados.

---

# Fluxo de Execução

A execução completa do notebook realiza automaticamente as seguintes etapas:

1. Importação das bibliotecas.
2. Carregamento dos dados de treinamento e teste.
3. Pré-processamento dos dados.
4. Normalização utilizando MinMaxScaler.
5. Treinamento do modelo Isolation Forest.
6. Treinamento do modelo Autoencoder.
7. Geração das previsões.
8. Avaliação dos modelos.
9. Construção das matrizes de confusão.
10. Comparação entre execução sequencial e paralela.
11. Geração dos gráficos e tabelas.

---

# Reprodução dos Resultados

Para reproduzir os resultados apresentados no relatório:

1. Instale todas as dependências.
2. Organize corretamente os arquivos do conjunto de dados.
3. Execute todas as células do notebook sem interrupções.
4. Aguarde a conclusão do treinamento dos modelos.
5. Ao final da execução serão exibidos:

- métricas de desempenho;
- matrizes de confusão;
- gráficos comparativos;
- tempos de execução sequencial e paralela;
- speedup obtido com processamento paralelo.

Os resultados produzidos deverão ser equivalentes aos apresentados no relatório, desde que sejam utilizadas as mesmas versões das bibliotecas e o mesmo conjunto de dados.

---

# Modelos Implementados

## Isolation Forest

Modelo não supervisionado baseado em árvores aleatórias para detecção de outliers.

Principais características:

- treinamento rápido;
- baixo custo computacional;
- adequado para grandes volumes de dados.

---

## Autoencoder

Rede neural não supervisionada que aprende uma representação compacta dos dados normais e utiliza o erro de reconstrução para identificar anomalias.

---

# Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Scikit-Learn
- TensorFlow / Keras
- Matplotlib
- Seaborn
- Multiprocessing
- Jupyter Notebook

---

# Resultados

O projeto compara o desempenho dos modelos por meio das seguintes métricas:

- Accuracy
- Precision
- Recall
- F1-Score

Também é apresentada uma análise do ganho de desempenho obtido através da execução paralela das predições.

---

# Autor

**Wesley Conceição**

Universidade Federal do Rio de Janeiro (UFRJ)

Projeto desenvolvido para a disciplina de Aprendizado de Máquina.
