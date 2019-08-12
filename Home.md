## How is the M-PSK modulator implemented?

The mapping of into the modulation symbols is done by the [following formula](https://www.mathworks.com/help/comm/ref/comm.pskmodulator-system-object.html?s_tid=doc_ta):

<p align="center" style="text-align: center;"><img align="center" src="https://tex.s2cms.ru/svg/%20r%20%3D%20exp(j%5Cphi%20%2B%20j2%5Cpi%20m%2FM)" alt=" r = exp(j\phi + j2\pi m/M)" /></p>

where <img src="https://tex.s2cms.ru/svg/%20%5Cphi%20" alt=" \phi " /> is the phase rotation, <img src="https://tex.s2cms.ru/svg/%20m%20" alt=" m " /> is the decimal input symbol, and <img src="https://tex.s2cms.ru/svg/%20M%20" alt=" M " /> is the modulation order.

The input <img src="https://tex.s2cms.ru/svg/%20m%20" alt=" m " /> should be in range between *0* and *M-1*.

If the input is binary, the conversion from binary to decimal should be done before.   

## Why Gray mapping is the default option?

The Gray mapping provides a more robust modulation scheme.
For example:

- Let us _**00**_ was transmitted. According to QPSK signal constellation, it is roughly _**0,7+0,7i**_.
- However, let's say because of strong noise _**0,4-0,1i**_ was detected. 
- It will be interpreted as _**11**_ in the binary mapping and _**01**_ in the Gray mapping

![](https://habrastorage.org/webt/r4/pb/nd/r4pbndcjgd0fuwlmdwexj7nwbbk.png)

Yes, the situation will be symmetric if the symbol is detected as _**-0,4-0,1i**_, however, the probability of this case is smaller.

## How the Hard decision demodulation is implemented?

[MathWorks company provides](https://www.mathworks.com/help/comm/ref/mpskdemodulatorbaseband.html) several algorithms to demodulate BPSK, QPSK, 8-PSK and other M-PSK modulations.

To reduce the number of implemented schemes the following way is used in our project:
- calculate LLRs (soft decision)
- map LLR to bits according to the sign of LLR (inverse of NRZ) 

So, this works. We guess the complexity issues are not the critical part due to hard output demodulators are not so popular. This phenomenon depends on channel decoders properties: e.g., Convolutional codes, Turbo convolutional codes and LDPC codes work better with LLR.

## Why for the soft outputs only Approximate LLR calculation algorithm is selected 

## Why 8-QAM, 32-QAM (and so on) are not implemented?
 ![](https://habrastorage.org/webt/f8/np/fw/f8npfwoj4nyjx0mahjw_bajvndo.png)