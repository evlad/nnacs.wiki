# Описание файла нейросети .nn

## Модель NARMA
Файл с описанием нейросети обладает возможностями задания не только структуры самой сети, но и способа её подключения в прикладную систему. В частности, имеется возможность описать нелинейную модель АРСС (NARMA) непосредственно в файле .nn:

![NARMA neural network model](https://github.com/evlad/nnacs/blob/master/_wiki_pictures/ru/nn_nnacs_narma_model_details.png)

В этом файле можно задать глубину регрессии и ширину окна скользящего среднего. При этом размерность данным может быть >1. Пример, приведенный выше, описывается следующими полями заголовка файла .nn:

```ini
;NeuCon NeuralNet 1.1
[NeuralNet Controller]
; Neural network architecture definition
2 3 ; Number of inputs and their repeat factor
4 ; Output repeat factor on the input
0 ; Feedback depth
... ; Hidden layers
linear 1 ; Output layer activation function type and output dimension
; Input delays:
0
1
2
; Output delays:
0
1
2
3
```

Модель NARMA при этом соответствует следующему представлению:

![f1]

Обучение и использование такой модели для заданного объекта проводится по нижеследующей схеме:

![NARMA neural network model training](https://github.com/evlad/nnacs/blob/master/_wiki_pictures/ru/nn_nnacs_narma_model_training.png)

## Модель NARMA с обратной связью
Формат файла также предполагает возможность описания нейросети с обратной связью. При этом возможна комбинация с NARMA моделью. Структура нейросети (включая обратную связь, которая является внешней по отношению к структуре нейросети) представлена ниже:

![NARMA neural network model with feedback link](https://github.com/evlad/nnacs/blob/master/_wiki_pictures/ru/nn_nnacs_narma_feedback_model_details.png)

Описание в файле для такой структуры описывается следующими полями заголовка файла .nn:

```ini
;NeuCon NeuralNet 1.1
[NeuralNet Controller]
; Neural network architecture definition
2 3 ; Number of inputs and their repeat factor
3 ; Output repeat factor on the input
1 ; Feedback depth
... ; Hidden layers
linear 1 ; Output layer activation function type and output dimension
; Input delays:
0
1
2
; Output delays:
0
1
2
```
Модель NARMA с обратными связями соответствует следующему представлению:

![f2]

Обучение и использование такой модели для заданного объекта проводится по схеме:

![NARMA neural network model training iwth feedback link](https://github.com/evlad/nnacs/blob/master/_wiki_pictures/ru/nn_nnacs_narma_feedback_model_training.png)


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\hat{y}(k%2B1)=\\mathcal{N}\left\(x_1(k),x_2(k),x_1(k-1),x_2(k-1),x_1(k-2),x_2(k-2),y(k),...,y(k-3)\right\)

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\hat{y}(k%2B1)=\\mathcal{N}\left\(x_1(k),x_2(k),x_1(k-1),x_2(k-1),x_1(k-2),x_2(k-2),y(k),...,y(k-2),\hat{y}(k)\right\)
