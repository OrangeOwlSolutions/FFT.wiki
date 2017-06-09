# What is ```fftshift```?

```fftshift``` rearranges a multidimensional discrete Fourier transform, represented by a multidimensional array ```X```, by shifting the zero-frequency component to the center of ```X```.

The following Figure illustrates the ```fftshift``` in one dimension.
![](http://www.gaussianwaves.com/gaussianwaves/wp-content/uploads/2015/11/FFTshift_Matlab_index.png)

The following Figure illustrates the ```fftshift``` in two dimensions.
![](http://3.bp.blogspot.com/-V1jgTpxSHBA/UeK1Z-eUgcI/AAAAAAAAAS4/meL_n_lNn1w/s1600/3rdresult_paint.PNG)

# The 1D ```fftshift``` in CUDA
The code at [FFTShift_1D.cu](https://github.com/OrangeOwlSolutions/FFT/blob/master/FFTShift/FFTShift_1D.cu) compares ```5``` different ways to perform the ```fftshift```. The first two approaches use _memory movements_, as in 

    [1] https://github.com/marwan-abdellah/cufftShift.
    [2] Marwan Abdellah, Salah Saleh, Ayman Eldeib and Amr Shaaraw, “High Performance Multi-dimensional (2D/3D) FFT-Shift 
        Implementation on Graphics Processing Units (GPUs)”, Proc. 6th Cairo International Biomedical Engineering Conf., 
        Cairo, Egypt, 2012.
    [3] CUFFTSHIFT: High Performance CUDA-accelerated FFT-Shift Library, 22nd High Performance Computing Symposium (HPC 2014), Tampa, FL, USA.

In particular, the first of the "memory-movement" approaches uses in-place operations, while the second exploits out-of-place operations. The only computational difference between the two is that in-place operations need a temporary variable to swap the two halves of the DFT sequence, while out-of-place operations not.

The other three approaches are based on a multiplication of the signal by a chessboard of ```1```s and ```-1```s in the case when the signal has an even number of elements. Indeed, the Discrete Fourier Transform (DFT) relation is given by

![DFT](http://latex.codecogs.com/gif.latex?X_k=\sum_{n=0}^{N-1}x_ne^{-j2\pi\frac{nk}{N}},&space;k=0,\ldots,N-1)

The DFT is a periodic sequence of period equal to ```N``` has zero frequency at the ```k=0``` index. On the other side, 

![DFT_shifted](http://latex.codecogs.com/gif.latex?X_{k-N/2}=\sum_{n=0}^{N-1}(-1)^n&space;x_ne^{-j2\pi\frac{nk}{N}},&space;k=0,\ldots,N-1)

has zero frequency at the ```k=N/2``` index.

It should be noticed that, in the case of an odd number of elements, to achieve the shift...non devi moltiplicare per la scacchiera..., ma per un esponenziale complesso.
