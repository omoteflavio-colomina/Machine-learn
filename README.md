# Classificação de Diabetes com Árvore de Decisão

Notebook de aprendizado supervisionado que treina uma árvore de decisão para classificar se uma paciente tem diabetes, a partir de indicadores clínicos (glicose, pressão sanguínea, IMC, idade, entre outros).

## Dataset

Conjunto de dados no estilo Pima Indians Diabetes, dividido em:
- `train.csv` — dados de treino, dentro de `diabetes-classification.zip`.
- `new_test.csv` — dados de teste, já com a coluna auxiliar `diabetes_svm`.

**Atributos:** número de gestações, concentração de glicose, pressão sanguínea, espessura da dobra cutânea, insulina sérica, IMC, histórico familiar de diabetes (pedigree) e idade.
**Alvo:** `diabetes` (0 = não, 1 = sim).

## O que o notebook faz

1. Carrega e explora os dados de treino (dimensões, distribuição das classes, tipos).
2. Visualiza a relação entre os atributos com uma matriz de dispersão (`plotly`).
3. Treina uma `DecisionTreeClassifier` (scikit-learn) e plota a árvore resultante.
4. Avalia o modelo no conjunto de teste com matriz de confusão, acurácia e acurácia balanceada.
5. Roda validação cruzada (5 folds) e compara média/desvio padrão do desempenho entre árvores de diferentes profundidades (`max_depth`), para discutir overfitting.

## Como rodar

Feito para o Google Colab, com o dataset salvo no Google Drive em `MyDrive/Data/Diabetes_Classificacao/`. Ao abrir no Colab, a primeira célula monta o Drive; as células seguintes leem o `.zip` e os `.csv` diretamente desse caminho.
