# Auto Encoders and Variational Auto Encoders-
**Auto Encoders- **
       Autoencoders is a unsupervised learning technique used to discover some latent space representation of data.In fact, a simple autoencoder often ends up learning a low-dimensional representation very similar to PCAs. In other words this algorithm is that applies backpropagation, setting the target values to be equal to the inputs.
**Example-**
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP9/AE_example.JPG)
**Variational Auto Encoders- **
       A variational autoencoder (VAE) provides a probabilistic manner for describing an observation in latent space. In neural net language, a variational autoencoder consists of an encoder, a decoder, and a loss function. 
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP9/variational%20Auto%20Encoders.JPG)
The encoder is a neural network. Its input is a datapoint x, its output is a hidden representation z, and it has weights and biases θ.The decoder is another neural net. Its input is the representation z, it outputs the parameters to the probability distribution of the data, and has weights and biases ϕ. The loss function of the variational autoencoder is the negative log-likelihood with a regularizer.
**Example-** 
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP9/VAE_Example.JPG)
**Data used-** MNIST Data 
**MNIST-** The MNIST database of handwritten digits, available from this page, has a training set of 60,000 examples, and a test set of 10,000 examples. It is a subset of a larger set available from NIST. The digits have been size-normalized and centered in a fixed-size image.

**1. Change Network Structure- Network Structure has 3 auto encoders and decoders **
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP9/Network_Structure.JPG)
**2. Try experimenting with different hyper-parameters- **
        Hyper Parameters used- learning_rate=0.001,
                               batch_size=100, 
                               training_epochs=20(train), training_epochs=50(VAE), training_epochs=40(VAE_2d)
Cost at training at each epoch-
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP9/output.JPG)
**3. Plot the reconstruction loss using matplotlib**
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP9/reconstruction.JPG)
**4. Visualize the 2d latent space using matplotlib**
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP9/2D_latent_space.JPG)
**5. Plot the clusters using matplotlib**
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP9/Cluster.png)
                               
Code Link-[ICP9 Source ](https://github.com/SaiSriNarne/BigDataAnalytics/tree/master/ICP9)