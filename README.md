# Detecção de Fraudes em Cartões de Crédito

📌 Sobre o projeto
Este projeto foi desenvolvido como parte de um desafio da DIO (Digital Innovation One), com o objetivo de aplicar técnicas de Machine Learning para identificar transações fraudulentas em cartões de crédito.
O principal desafio é o desbalanceamento dos dados: aproximadamente 99,8% das transações são legítimas, enquanto apenas uma pequena parcela representa fraudes.

🎯 Objetivo
Desenvolver e comparar modelos de classificação capazes de identificar transações fraudulentas, priorizando métricas adequadas para bases desbalanceadas.

📊 Base de dados
Foi utilizado o dataset Credit Card Fraud Detection, disponibilizado pelo TensorFlow.

Fonte: https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

A coluna Class representa o resultado:

0: transação normal.
1: transação fraudulenta.
As variáveis V1 a V28 passaram por transformação PCA para proteção da privacidade.

A base é carregada diretamente pela URL do notebook, sem necessidade de armazenar o CSV no repositório.

🛠️ Tecnologias utilizadas
Python
Pandas
NumPy
Scikit-learn
Imbalanced-learn
XGBoost
SHAP
Matplotlib
Seaborn

⚙️ Etapas desenvolvidas
Carregamento e exploração dos dados.
Transformação logarítmica da variável Amount.
Padronização de variáveis.
Separação dos dados em treino e teste com estratificação.
Treinamento de modelos de classificação.
Experimentação com undersampling e SMOTE.
Ajuste do limiar de decisão.
Otimização de hiperparâmetros com GridSearchCV.
Interpretação das variáveis utilizando SHAP.

 Modelos avaliados
Regressão Logística.
Random Forest.
Random Forest com SMOTE.
XGBoost.

📈 Resultados
Os modelos foram avaliados utilizando precisão, recall e F1-score, considerando a identificação da classe minoritária (fraudes).


Modelo	Precisão	Recall	F1-score
Regressão Logística	85,85%	61,49%	71,65%
Random Forest	83,58%	75,68%	79,43%
Random Forest SMOTE	54,67%	83,11%	65,95%
XGBoost	94,26%	77,70%	85,19%
O XGBoost apresentou o melhor F1-score, de 85,19%, e a maior precisão, de 94,26%.
O Random Forest com SMOTE apresentou o maior recall, de 83,11%, demonstrando maior capacidade de identificar transações fraudulentas, embora tenha apresentado mais falsos positivos.

Esses resultados demonstram que a escolha do modelo depende do objetivo da análise, principalmente quando se trabalha com dados desbalanceados.

🔎 Explicabilidade com SHAP
Foi utilizada a biblioteca SHAP para analisar a influência das variáveis nas previsões do modelo otimizado com GridSearchCV.

O gráfico de importância das variáveis está disponível no notebook.

📚 Aprendizados
Durante o desenvolvimento, foram praticados conceitos de:

Classificação supervisionada.
Tratamento de dados desbalanceados.
Undersampling e oversampling.
Avaliação de modelos com precisão, recall e F1-score.
Ajuste de limiar de decisão.
Otimização de hiperparâmetros.
Interpretação de modelos de Machine Learning com SHAP.


🚀 Como executar
Acesse o notebook disponibilizado neste repositório.
Abra o arquivo no Google Colab.
Execute as células na ordem apresentada.
O dataset será carregado diretamente pela URL.

🔮 Melhorias futuras
Comparar mais estratégias de balanceamento.
Testar outros algoritmos de classificação.
Ampliar a busca de hiperparâmetros.
Desenvolver variáveis comportamentais das transações.
Aprimorar a explicabilidade dos modelos.
👩‍💻 Autoria
Projeto desenvolvido como desafio prático de Machine Learning da DIO (Digital Innovation One).
