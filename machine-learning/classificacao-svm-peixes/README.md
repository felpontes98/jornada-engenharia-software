# Classificação Morfológica de Peixes com Support Vector Machines (SVM)

Neste projeto, desenvolvi um modelo SVM para classificar famílias de peixes a partir de características morfológicas. Usei o dataset Fishmorph, baixado pelo KaggleHub.

## Objetivo

Meu objetivo é prever a família do peixe indicada pela variável `Family`.

## Tecnologias e Ferramentas

*   **Linguagem:** Python
*   **Manipulação de Dados:** Pandas, NumPy
*   **Visualização:** Matplotlib, Seaborn
*   **Machine Learning:** Scikit-Learn (SVM, LabelEncoder, StandardScaler, GridSearchCV)
*   **Ingestão:** KaggleHub

## Etapas do Projeto

*   **Dataset:** Baixei o dataset Fishmorph e usei o arquivo `FISHMORPH_Family_Dataset.csv`. A base original tem 8.342 registros e 11 colunas.
*   **Limpeza:** Removi as colunas `CPt` e `PFs` e uma linha duplicada. Na exploração inicial, não encontrei valores ausentes; por isso, o preenchimento pela média não alterou a base.
*   **Classes:** Mantive as famílias com pelo menos sete registros para permitir a validação cruzada em cinco partes. Das 197 famílias originais, usei 107, totalizando 8.130 registros.
*   **Preparação:** Converti os rótulos de `Family` para códigos numéricos com `LabelEncoder` e usei oito características morfológicas: `MBl`, `BEl`, `VEp`, `REs`, `OGp`, `RMl`, `BLs` e `PFv`.
*   **Separação e padronização:** Dividi os dados em 80% para treino e 20% para teste, preservando a proporção das classes. Ajustei o `StandardScaler` no treino e apliquei a mesma transformação no teste.
*   **Otimização:** Usei `GridSearchCV` com validação cruzada em cinco partes. Testei quatro kernels, quatro valores de `C` e quatro valores de `gamma`, totalizando 64 combinações. Como não defini outra métrica, a busca selecionou os parâmetros pela acurácia padrão do SVC.
*   **Avaliação:** Calculei a acurácia no conjunto de teste, gerei o relatório de classificação e visualizei a matriz de confusão.

Como ajustei o scaler em todo o conjunto de treino antes da validação cruzada, os folds internos compartilham esses parâmetros de padronização. Mantive o conjunto de teste separado do ajuste.

## Resultado da Execução

Minha melhor configuração usa o kernel RBF, `C=10` e `gamma=0.1`.

*   Acurácia média na validação cruzada: **62,79%**
*   Acurácia no conjunto de teste: **64,21%**

## Como Executar

```bash
python -m pip install -r requirements.txt
```

Abro `svm_fishmorph_classification.ipynb` em um ambiente Jupyter ou no VS Code e executo as células em ordem.

## Autor

Felipe Pontes - *Estudante de Engenharia de Software*
