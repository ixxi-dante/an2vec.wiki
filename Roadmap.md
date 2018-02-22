This is not so much a plan as a map-as-we-explore, to make sense of the literature and show how it all fits together.

**Legend**

✔ = read, in great detail or as much as necessary

🔴 = not yet read, higher priority

🔵 = not yet read, lower priority

🌕 = not read, no need

🐝 = current focus of work

📒 = link to a notebook


# General idea: learn to recursively aggregate+transform a node's neighbourhood features

## Core methods

See [✔Hamilton, Ying, & Leskovec, 2017, “Representation Learning on Graphs: Methods and Applications.”](http://arxiv.org/abs/1709.05584) for a good overview. In short, training of the aggregation and transformation operations can be done using (in order of increasing performance):

* **graph convolutions** ([✔Kipf & Welling, 2016, “Semi-Supervised Classification with Graph Convolutional Networks”](http://arxiv.org/abs/1609.02907), relying on [✔Tchebychev approximation to Graph convolutions](http://arxiv.org/abs/1606.09375)). This is the GCN approach, it's *transductive*, learning labels for unlabelled nodes in a graph where some nodes are already labelled, i.e. it's semi-supervised. We explore this in [📒gcn-supervised](https://github.com/ixxi-dante/nw2vec/blob/master/gcn-supervised.ipynb).
* **learned transformation rules** of the neighbouring features ([✔Hamilton, Ying, & Leskovec, 2017, “Inductive Representation Learning on Large Graphs”](http://arxiv.org/abs/1706.02216)). This is the GraphSAGE approach, it's *inductive* i.e. it can generalise to unseen nodes and unseen graphs. *GraphSAGE also implements minibatches for training.*
* **learned attention** on neighbours ([✔Veličković et al., 2017, “Graph Attention Networks”](http://arxiv.org/abs/1710.10903)). This is the GAT approach, it's also *inductive*.

  *Attention is a technique to learn which parts of the whole data to focus on, which is a very powerful means of learning what structures to attend to.*

Incorporating features on edges can be done using:

* **bipartite graphs** ([✔van den Berg, Kipf, & Welling, 2017, “Graph Convolutional Matrix Completion”](http://arxiv.org/abs/1706.02263), and [🔵Schlichtkrull et al., 2017, “Modeling Relational Data with Graph Convolutional Networks”](http://arxiv.org/abs/1703.06103))
* **edge-related attention** mechanisms (see [✔Olah & Carter, 2016, “Attention and Augmented Recurrent Neural Networks”](https://doi.org/10.23915/distill.00001) for ideas)

Implementation improvements:

* GraphSAGE shows how to use **minibatches**
* [✔Chen & Zhu, 2017 “Stochastic Training of Graph Convolutional Networks”](http://arxiv.org/abs/1710.10568) shows how to use **dropout in neighbourhood sampling**


## Unsupervised learning

Can be achieved using an **intrinsic objective** that encourages embeddings to be close to each other for neighbours, and far from each other for non-neighbours (e.g. GraphSAGE unsupervised version).

🐝 Rather, we are going to use an **auto-encoder** setting. This can be:

* the most basic, **reconstructing the adjacency matrix** ([✔Kipf & Welling, 2016, “Variational Graph Auto-Encoders”](http://arxiv.org/abs/1611.07308), relying on [🔴Variational Bayes](https://www.cse.buffalo.edu//faculty/mbeal/thesis/) and Variational Auto-Encoders [✔1](http://arxiv.org/abs/1312.6114) [✔2](http://arxiv.org/abs/1401.4082), see tutorials [✔1](https://arxiv.org/abs/1606.05908) [✔2](https://jaan.io/what-is-variational-autoencoder-vae-tutorial/))
* our first project: **reconstructing features of the nodes** also (not only the edges through adjacency matrix) in order to make the representations useful
* possible second project: **reconstructing features on the edges** also

Interpreting the auto-encoder can be done by:

* **generating samples** from different representation, varying some dimensions and looking at the output
* creating the **reconstruction-cost curve** and looking at its shape (does it have steps? are there canonical dimension numbers in the graph features?)
* **intermediate layer understanding** techniques ([🔵Alain & Bengio, 2016, “Understanding Intermediate Layers Using Linear Classifier Probes”](http://arxiv.org/abs/1610.01644))
* encouraging a **disentangled latent space** (see refs in [🔵Generative Latent Attentive Sampler](https://github.com/dojoteef/glas)


# Orthogonal improvements

There are a number of well-known (even "best practice") improvements that can be applied orthogonally to the models developed above.

## Regularisation classics for better generalisation

Several techniques are commonly used on top of general neural network principles to make learning more robust and generalisable:

* [✔Vincent et al., 2010, “Stacked Denoising Autoencoders: Learning Useful Representations in a Deep Network with a Local Denoising Criterion”](http://www.jmlr.org/papers/v11/vincent10a.html)
* [🔴Nitish Srivastava et al., 2014, “Dropout: A Simple Way to Prevent Neural Networks from Overfitting”](http://jmlr.org/papers/v15/srivastava14a.html), which seems to generalise denoising techniques
* [🔵Im, Ahn, Memisevic, & Bengio, 2015, “Denoising Criterion for Variational Auto-Encoding Framework”](https://arxiv.org/abs/1511.06406), which adds denoising to the Variational Auto-Encoding, and may clarify the link between DAE and VAE
* [🔵Sparsity constraints](http://ufldl.stanford.edu/wiki/index.php/Autoencoders_and_Sparsity) in the optimised function


## Compression of the networks once trained

Learned networks can be very effectively compressed by creating a model (e.g. Gaussian mixture) of the weights at each layer. This also makes all the weights much sparser, which could help for the interpretation of autoencoders. [🔵Federici, Ullrich, & Welling, 2017, “Improved Bayesian Compression,”](http://arxiv.org/abs/1711.06494) is the state of the art.


## Higher-order graph interactions

The above techniques rely on node-to-node interactions directly through edges. Higher-order local structure can be incorporated by using the adjacency matrices for graphlets (not only edges), [✔Rossi, Ahmed, & Koh, 2018, “HONE: Higher-Order Network Embeddings”](http://arxiv.org/abs/1801.09303) (relying on [🌕Graphlets](https://doi.org/10.1093/bioinformatics/btl301) and 🌕 [Bregman Divergences](http://arxiv.org/abs/1702.04877)).


# Classics collected on the way

Exploring the literature shows several classical papers are repeatedly cited. They're worth reading some day to deepen understanding of NNs:

* [🔵Hinton & Salakhutdinov, 2006, “Reducing the Dimensionality of Data with Neural Networks”](https://doi.org/10.1126/science.1127647)
* [✔Rumelhart, Hinton, & Williams, 1986, “Learning Representations by Back-Propagating Errors”](https://doi.org/10.1038/323533a0)

Also a few papers that should give a good overview of some aspect of the field:

* [🔵Bengio, Courville, & Vincent, 2012, “Representation Learning: A Review and New Perspectives”](http://arxiv.org/abs/1206.5538)
* [🔵Hauser & Ray, 2017, “Principles of Riemannian Geometry in Neural Networks”](http://papers.nips.cc/paper/6873-principles-of-riemannian-geometry-in-neural-networks)