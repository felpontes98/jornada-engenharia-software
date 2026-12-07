# Classificação de Aprovação de Crédito com Support Vector Machines (SVM)

Neste projeto, desenvolvemos um modelo SVM para classificar solicitações de crédito usando o dataset [Credit Card Approval](https://www.kaggle.com/datasets/youssefaboelwafa/credit-card-approval), baixado pelo KaggleHub.

## Objetivo

Nosso objetivo é prever a classe de aprovação: `+` representa uma solicitação aprovada e `-` uma solicitação não aprovada.

## Tecnologias e Ferramentas

*   **Linguagem:** Python
*   **Manipulação de Dados:** Pandas, NumPy
*   **Visualização:** Matplotlib, Seaborn
*   **Machine Learning:** Scikit-Learn (SVM, OneHotEncoder, StandardScaler, GridSearchCV)
*   **Ingestão:** KaggleHub

## Etapas do Projeto

*   **Dataset:** Trabalhamos com 690 registros, 15 características anônimas (`A1` a `A15`) e a classe de aprovação.
*   **Valores ausentes:** Encontramos 67 valores ausentes nas características. Preenchemos os valores numéricos com medianas e os categóricos com modas calculadas somente no conjunto de treino.
*   **Preparação:** Convertemos `+` e `-` para 1 e 0. Padronizamos as características numéricas e codificamos as categorias com `OneHotEncoder`, ajustado apenas no treino.
*   **Otimização:** Usamos `GridSearchCV` diretamente com `SVC` para comparar três valores de `C`, os kernels linear e RBF e, no RBF, `gamma="scale"` e `gamma="auto"`, usando validação cruzada em cinco partes e F1-score.
*   **Avaliação:** Observamos a acurácia, as métricas por classe e a matriz de confusão.

Calculamos os valores de preenchimento e ajustamos o scaler e o codificador em todo o conjunto de treino antes da validação cruzada. Por isso, os folds internos compartilham esses parâmetros, embora mantenhamos o conjunto de teste separado.

## Resultado da Execução

Nossa melhor configuração usa o kernel linear e `C=0.1`.

*   F1-score médio na validação cruzada: **83,79%**
*   Acurácia no conjunto de teste: **91,30%**
*   Precisão da classe aprovada: **85%**
*   Recall da classe aprovada: **98%**
*   F1-score da classe aprovada: **91%**

Na matriz de confusão, observamos 66 solicitações não aprovadas corretamente, 11 falsos positivos, uma aprovação não identificada e 60 aprovações corretas.

## Como Executar

```bash
python -m pip install -r requirements.txt
```

Abrimos `summit-loan-risk-prediction.ipynb` em um ambiente Jupyter ou no VS Code e executamos as células em ordem.

## Autores

Felipe Pontes - *Estudante de Engenharia de Software*
Larissa Santo - *Estudante de Engenharia de Software*
