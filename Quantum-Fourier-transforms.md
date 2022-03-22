# Quantum Fourier Transforms

One of the most often implemented quantum algorithms is a Quantum Fourier Transform. Many key quantum applications rely on such QFTs. However, for radio astronomy the QFT has significant drawbacks.

1. Building an accurate QFT is difficult. A key algorithm like Shor's has proven that an approximate QFT is sufficiently accurate for that purpose. It is not clear that the same can be said for radio astronomy..
2. Furthermore, in radio astronomy all of the results of the FFT are used to further process and reprocess data iteratively. Since it is impossible to extract all quantum state from a quantum computer when reading out results, this will inevitably lead to loss of data, unless all of the processing is done in the quantum domain.

These issues were exposed fairly early on in the project and caused us to abandon this line of inquiry for now.
