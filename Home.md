Welcome to the Neural-Network wiki! This neural network is a 4-year project. I plan to use the network to predict data using a given dataset. 

## How it Works
The algorithm is a 2 layer multi-perceptron network. The first layer takes in an input from the user. That input is then multiplied by a random weight and bias. Once the weight is applied, the output is ran through an activation function (sigmoid function) to limit the result 0 <= x <= 1. The output of the input (**IO**) runs into a second layer perceptron with the same structure. This will produce an output of the 2nd layer (**OO**). After the final output is given by the algorithm, the program must critique the weights and biases of both layers to narrow the result. We can calculate the error of **OO** very easily during training by comparing the algorithm's output with the correct answer and adjust appropriately. Using the derivative of the sigmoid function, we can perform backpropagation to adjust **IO**. 


