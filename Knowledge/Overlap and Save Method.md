# Overlap and Save Method

The overlap and save method is a scheme from digital signal processing that can be used for example to perform linear filtering on very long time domain signals.

#### Sources

Textbook explanation: Proakis - Digital Signal Processing chapter 7.3.2

[Video with a simple example](https://www.youtube.com/watch?v=HhGd1xvFgjE).

#### Explanation

If the time domain signal $x[n]$ is split into blocks of length$L$ and we want to pass them through an FIR filter with $M$ coefficients $h[n]$, we would do it with the following procedure, which actually processes $N = L + M -1$ samples of the output signal $y[n]$ at once:

> Calculate the number of padding samples needed: we will pad the $L$ samples from the signal $x[n]$ we want to process with $N-L = M-1$ previous samples from the left and call it the block with index $i$: $x_i[n]$.
>
> The block $x_i[n]$ of length $M$ is transformed to the frequency domain via the DFT, we we multiply it with the frequency domain filter response $H[k]$. Since both $X_i[k]$ and $H[k]$ need to have the same length for this multiplication, we pad $h[n]$ with $N-M$ zeros before calculating it's DFT.
>
> After calculating the frequency domain filter outputs $Y_i[k]$, we apply the IDFT, transform the blocks back to the time domain, remove the first $M-1$ samples that we added previously, and put the blocks $y_i[n]$ back into one continuous sequence.



![image.png](Assets/Overlap%20and%20Save%20Method.assets/image.png)
