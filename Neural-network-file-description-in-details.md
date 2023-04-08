# Описание файла нейросети .nn

## Многослойный перцептрон
В файле представлена информация о структуре, весовых коэффициентах и масштабировании входных и выходных значений для полносвязной искусственной нейронной сети типа "Multilayer Perceptron":

![nn_nnacs_mlp_for_xor](https://user-images.githubusercontent.com/5372120/230741244-9871f754-0a9d-413c-9bf1-4104f038ba17.png)

Формат файла, описывающего заданную на рисунке структуру, представлен ниже:

```ini
;NeuCon NeuralNet 1.1
[NeuralNet]
; Neural network architecture definition
2 1	 ; Number of inputs and their repeat factor
0	 ; Output repeat factor on the input
0	 ; Feedback depth
1	 ; Number of hidden layers
2	 ; Hidden layer
tanh 1	 ; Output layer
; Input delays:
0
; Output delays:
; Neural network:
; Layer #0  (2 inputs, 2 neurons)
-0.143717	 ; Neuron #0 (bias / weights):
-0.0362816
0.0282443
0.0551232	 ; Neuron #1 (bias / weights):
-0.156606
0.0767524
; Layer #1  (2 inputs, 1 neurons)
0.000894407	 ; Neuron #0 (bias / weights):
-0.0404674
-0.151833
; Input scaler:
-1 1	 ; min max
-1 1	 ; min max
; Output scaler:
-1 1	 ; min max
```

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

Задержанные сигналы на входе могут быть взяты с произвольной задержкой, которая задается в файле .nn в строках, помеченных Input delays и Output delays. Например, на схеме ниже изображена NARMA-модель, заданная для векторного x и векторного y в общем виде так:

![f2]

![NARMA neural network model with custom delays](https://github.com/evlad/nnacs/blob/master/_wiki_pictures/ru/nn_nnacs_narma_delays_model_details.png)

Нейронная сеть для такой модели будет иметь следующее описание:

```ini
;NeuCon NeuralNet 1.1
[NeuralNet Controller]
; Neural network architecture definition
2 3 ; Number of inputs and their repeat factor
4 ; Output repeat factor on the input
0 ; Feedback depth
... ; Hidden layers
linear 2 ; Output layer activation function type and output dimension
; Input delays:
0
2
6
; Output delays:
1
3
```

## Модель NARMA с обратной связью
Формат файла также предполагает возможность описания нейросети с обратной связью. При этом возможна комбинация с NARMA моделью. Структура нейросети (включая обратную связь, которая является внешней по отношению к структуре нейросети) представлена ниже:

![NARMA neural network model with feedback link](https://github.com/evlad/nnacs/blob/master/_wiki_pictures/ru/nn_nnacs_narma_feedback_model_details.png)

Описание такой структуры задается следующими полями заголовка файла .nn:

```ini
;NeuCon NeuralNet 1.1
[NeuralNet Controller]
; Neural network architecture definition
2 3 ; Number of inputs and their repeat factor
3 ; Output repeat factor on the input
1 ; Feedback depth
... ; Hidden layers
tanh 1 ; Output layer activation function type and output dimension
; Input delays:
0
1
2
; Output delays:
0
1
2
```
Описанная модель NARMA с обратными связями соответствует следующему представлению:

![f3]

Обучение и использование такой модели для заданного объекта проводится по схеме:

![NARMA neural network model training iwth feedback link](https://github.com/evlad/nnacs/blob/master/_wiki_pictures/ru/nn_nnacs_narma_feedback_model_training.png)


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\hat{y_1}(k%2B1)=\\mathcal{N}\left\(x_1(k),x_2(k),x_1(k-1),x_2(k-1),x_1(k-2),x_2(k-2),y_1(k),...,y_1(k-3)\right\)

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\hat{y}(k%2B1)=\\mathcal{N}\left\(x(k),x(k-2),x(k-6),y(k-1),y(k-3)\right\)

[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\hat{y_1}(k%2B1)=\\mathcal{N}\left\(x_1(k),x_2(k),x_1(k-1),x_2(k-1),x_1(k-2),x_2(k-2),y_1(k),...,y_1(k-2),\hat{y_1}(k)\right\)
