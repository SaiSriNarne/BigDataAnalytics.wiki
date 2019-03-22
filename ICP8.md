# Problem-
    Increase the number of 20 News group dataset categories to 5
    Perform dimensionality reduction using Deep Autoencoders
    Finally Apply K-means clustering and visualize the groups
    Try experimenting with different hyper-parameters

# Autoencoders-
    Autoencoders are an unsupervised learning technique in which we leverage neural networks for the task of representation learning. Specifically, we'll design a neural network architecture such that we impose a bottleneck in the network which forces a compressed knowledge representation of the original input.
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP8/autoencoder_schema.jpg)
Advantages of Autoencoders-
* An autoencoder doesn’t have to learn dense layers, it can use convolutional layers to learn too, which could be better for video, image and series data
* An autoencoder gives a representation as the output of each layer, and maybe having multiple representations of different dimensions is useful
* An autoencoder could let you make use of pretrained layers from another model, to apply transfer learning to prime the encoder/decoder
# Dataset-
[20 News group Data](http://qwone.com/~jason/20Newsgroups/)
# Increase the number of 20 News group dataset categories to 5-
categories_3NG = ['comp.graphics', 'rec.sport.baseball', 'talk.politics.guns','talk.politics.misc','rec.motorcycles']
    dataset = fetch_20newsgroups(subset='train', categories=categories_3NG,
                                 shuffle=True, random_state=42)

Number of colors and range value is updated accordingly to show 5 clusters:

colors = [('c', '1'),('g', '2'),('m','3'),('r','4'),('k','4')] /* 5 colors to represent 5 cluster data */
plt.figure(figsize=(14, 5))
for num in range(5): /* Cluster size=5 */

Hyperparamters remains same and code is executed for 3 categories:
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP8/Intial_graph.JPG)

NMI score is shown below:
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP8/NMI_Initially.JPG)
Using CountVectorizer:
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP8/count_vectorization.JPG)
Hyperparameters changed learning rate and stop learning-
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP8/parameters.JPG)
By changing hyperparameters as shown below and instead of using tfidf using countvectorizer NMI score is improved till 41.21
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP8/NMI_Count_parameters.JPG)

learning_rate = 0.0020  # ---------- The learning rate.
stop_learning = 1.05 # --------------------- The stop learning point.

NMI Score:
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP8/NMI_Count_parameters.JPG)

Source Code- https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP8/autoencoder_clustering-1.py