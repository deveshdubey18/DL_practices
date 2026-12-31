# Notes for Back Propogation intuition


#### **Backpropagation** : The algorithm used to train neural networks by finding the best weights and biases so predictions are accurate.

### working
The 4-Step Loop:
```
-> Initialize: Start with random (or simple like 1 and 0) weights and biases.
-> Forward Propagation: Feed one data row (e.g., CGPA and IQ) into the network to get a prediction.
-> Calculate Loss: Compare the prediction ($\hat{y}$) with the actual answer ($y$) to measure the mistake.
-> Update Backward: Go backward through the network and tweak the weights and biases to reduce that mistake.
-> Chain Rule (Simple Idea): Tracks how an earlier weight affects the final loss step-by-step backward to know how much to adjust it.
-> Epochs: Repeating this loop over all data rows multiple times until the loss is as small as possible.
```


# **Vanishing Gradient** problem in Deep NN and backpropogation

### explanation :- 
    - occurs in  Deep Neural Networks(multiple hidden layers) and back propogation model
    - here values of new weights same as old weights
    - perc. of change if very low

### how to recognize :
    - when loss function dosent change aven after 1000's of epochs

### how to handle VGP(Vanishing Gradient problem) :
    - reduce model complexity.(reduce no. of hidden layers)
    - use ReLU Activation function
    - proper weight intialisaation technique
    - batch normalization

## Exploding Gradient problem is opposite of VGP. here changes are very large.

## **Early Stop and callbacks**
- These is used to handle overfitting automatically
- it stops the further epochs 

* how to use:
- use "callback=" parameter in .fit()
- its value is a object of EarlyStop() class.


