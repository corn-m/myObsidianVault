# Diffusion Models

- Watched a video on **diffusion models**. What I took away from it:

    These models are used in order to **remove gaussian noise** from (e.g.) an image. They are trained by gradually adding noise to an image until there is only noise left, and providing these increasingly noisy images as input to the reconstruction task.
In order to use these models for image generation, you can also add some embedings of text (image descriptions) during training.

    To map this idea to my problem, I guess I could save the signal at different stages in the propagation along the fiber and use these increasingly distorted signals as data points for training a "nonlinear de-noising" (diffusion) model.

    The embeding of text is not necessary in my case, as we train to reconstruct the original signal.





What actually happens is that the network get's a noisy image and a timestep as inputs, and then makes a prediction on the noise that was added to the input in this timestep. This predicted noise is compared to the actual noise during training, and during inference it can be subtracted from the noise sample.
