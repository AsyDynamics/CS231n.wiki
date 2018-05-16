## Other notes
### Activation function
* The function of artificial neuron - calculates a “weighted sum” of its input, adds a bias and then decides whether it should be “fired” or not, $ Y = W * x + b $
* Now the value of Y could be -inf to +inf, the neuron doesn't know the bounds to fire
* Then the activation function is introduced for this purpose
* Multiple types of activation function, step function, sigmoid function, linear function, tanh function, ReLu function (max(0,output)), in other words, thresholded at zero.
* ReLu - may die! People tend to initialize with slightly positive biases
* Leaky ReLu - does not saturate, not die. $ max(alpha*x,x) $

### Learning rate
* reference: https://towardsdatascience.com/understanding-learning-rates-and-how-it-improves-performance-in-deep-learning-d0d4059c1c10
* Hyperparameter that control how much we adjust the weights with respect to loss gradient
* new_weight = existing_weight — learning_rate * gradient
* Lower value - slower travel along the downward slope
* Better way to determine the learning rate - start with a rather low rate, increase it linearly or exponentially at each iteration
* In keras, use 


## Notes 1
### Single neuron as linear classifier 
* Binary Softmax classifier
* Binary SVM
* Regularization interpretation

## Lecture 6
* Small (random) weights may work fine with small neural networks, but when it gets larger or deeper, all activations become zero. 

### Cross validation
### Data preprocessing
### Batch normalization
### Babysitting learning process
### Hyperparameter searching
