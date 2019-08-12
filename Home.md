## How the Hard decision demodulation is implemented?

The [MathWorks company provides](https://www.mathworks.com/help/comm/ref/mpskdemodulatorbaseband.html) several algorithms to demodulate BPSK, QPSK, 8-PSK and other M-PSK modulation schemes.

To reduce the number of implemented schemes the following way is used in our project:
- calculate LLRs (soft decision)
- map LLR to bits according to the sign of LLR (inverse of NRZ) 

## Why for the soft outputs only Approximate LLR calculation algorithm is selected 

## Why Gray mapping is the default option?