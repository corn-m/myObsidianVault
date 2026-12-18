# Variational Autoencoder

Variational autoencoders are a special version of autoencoders, which, instead of learning to compress the input to a real valued latent space, learn the mean and the variance of a Gaussian distribution. These $\mu$ and $\sigma$ vectors are what defines the learned latent space.



![Image.png](Assets/Variational%20Autoencoder.assets/Image.png)

[Source](https://riccardo-cantini.netlify.app/post/cnn_vae_mnist/)



### What does it mean to "learn a distribution"?

As far as I understand it today, the difference between an autoencoder (AE) and a variational AE (VAE) is that in AEs, the encoder learns to project the input onto a latent space that is made up out of $N$ real valued nodes. Each of these nodes values could be interpreted as the presence of a feature in the input. Once you give the AE an input, the projection is calculated and the decoder reconstructs the input from these $N$ values.

On the other hand, the encoder in a VAE projects the input onto $N$ normal distributions, more specifially it puts out $N$ means $\mu$ and $N$ variances $\sigma$ in the latent space. When the decoder reconstructs the input, rather than taking the values $\mu$ and $\sigma$ directly, it uses them to sample from the normal distribution that they describe.

My current guess is that this makes the entire model more descriptive (?). Since the output of the latent space is probabilistic, and since we try to reconstruct the input exactly at the output, the entire model has to be more precise and find a projection from input to latent space that contains exactly and only the information necessary for reconstruction.





### Sources

[Autoencoders in Deep Learning: Tutorial & Use Cases [2024]](https://www.v7labs.com/blog/autoencoders-guide)

[Let's play with MNIST! Generate digits with Convolutional Variational Autoencoders | Riccardo Cantini](https://riccardo-cantini.netlify.app/post/cnn_vae_mnist/)


