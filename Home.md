# Deep Learning Codes

This repo will contain several machine learning building blocks that can be combined for use in deep learning using the Theano and Lasagne Libraries. 

## Sparse De-noising Auto-Encoder

The 1st contribution is a Sparse De-noising Auto-Encoder. De-noising Auto-Encoders have become very popular - adding noise to the input is easy and improves the features learned. While keeping track of the average activation is perhaps less trivial - but necessary to implement the Sparse Auto-Encoder. This has been implemented here. Note that to build deep architectures the Auto-Encoders can be stacked where the output of one auto-encoder becomes the input to the next as seen in [1]. For more info on sparse auto-encoders see [2].

## Multi-Layer Perceptron

## Convolutional Deep Auto-Encoder

## CNN's

### Refs
[1] Vincent, Pascal, et al. "Stacked denoising autoencoders: Learning useful representations in a deep network with a local denoising criterion." The Journal of Machine Learning Research 11 (2010): 3371-3408.

[2] https://web.stanford.edu/class/cs294a/sparseAutoencoder.pdf