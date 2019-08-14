## How is the M-PSK modulator implemented?

![](https://images.livemint.com/rf/Image-621x414/LiveMint/Period2/2017/01/03/Photos/Processed/ai-kmyH--621x414@LiveMint.jpg)

The mapping of into the modulation symbols is done by the [following formula](https://www.mathworks.com/help/comm/ref/comm.pskmodulator-system-object.html?s_tid=doc_ta):

<p align="center" style="text-align: center;"><img align="center" src="https://tex.s2cms.ru/svg/%20r%20%3D%20exp(j%5Cphi%20%2B%20j2%5Cpi%20m%2FM)" alt=" r = exp(j\phi + j2\pi m/M)" /></p>

where <img src="https://tex.s2cms.ru/svg/%20%5Cphi%20" alt=" \phi " /> is the phase rotation, <img src="https://tex.s2cms.ru/svg/%20m%20" alt=" m " /> is the decimal input symbol, and <img src="https://tex.s2cms.ru/svg/%20M%20" alt=" M " /> is the modulation order.

The input <img src="https://tex.s2cms.ru/svg/%20m%20" alt=" m " /> should be in range between *0* and *M-1*.

If the input is binary, the conversion from binary to decimal should be done before. Therefore, additional supportive method is implemented:

``` python
    def __de2bin(self, s):
        b = []
        for i in s:
            a = bin(i)[2:]
            if len(a) < np.log2(self.M):
                a = int((np.log2(self.M) - len(a)))*'0'+a
            if np.log2(self.M)%2 == 0:
                a = a[::-1]
            b.append(a)
        return b
```

This method has an additional heuristic: the bit sequence of "even" modulation schemes (e.g., QPSK) should be read right to left. 

## Why 8-QAM, 32-QAM (and so on) are not implemented?

Now the QAM modulation is designed as in [**qammod** Octave function](https://octave.sourceforge.io/communications/function/qammod.html). It requires only "even" (in sense, that log2(M) is even, *M* is modulation order) modulation schemes (4-QAM, 16-QAM, 64-QAM and so on).

Actually, this fact has its own reasons:
- the modulation algorithm for these modulation schemes is universal and simple;
- there are no "odd" modulation schemes in [popular wireless communication standards](https://www.quora.com/What-different-modulation-techniques-are-used-in-1G-2G-3G-4G-and-5G).

The last thesis may relate to the error performance of the QAM modulation schemes:

![](https://habrastorage.org/webt/f8/np/fw/f8npfwoj4nyjx0mahjw_bajvndo.png) 

*Bit-error ratio curves. Generated with use of [bertool](https://www.mathworks.com/help/comm/ref/bertool.html) MatLab utility*

For example, the difference in error performance between 32-QAM and 64-QAM is comparable, and, hence, to switch from 16-QAM is better than to 32-QAM. Isn't it?     

## Why Gray mapping is the default option?

The Gray mapping provides a more robust modulation scheme.
For example:

- Let us _**00**_ was transmitted. According to QPSK signal constellation, it is roughly _**0,7+0,7i**_.
- However, let's say because of strong noise _**0,4-0,1i**_ was detected. 
- It will be interpreted as _**11**_ in the binary mapping and _**01**_ in the Gray mapping

![](https://habrastorage.org/webt/r4/pb/nd/r4pbndcjgd0fuwlmdwexj7nwbbk.png)

Yes, the situation will be symmetric if the symbol is detected as _**-0,4-0,1i**_, however, the probability of this case is smaller.

## How the Hard decision demodulation is implemented?

![](https://improvingpolice.files.wordpress.com/2019/01/download-2.jpg?w=353)

[MathWorks company provides](https://www.mathworks.com/help/comm/ref/mpskdemodulatorbaseband.html) several algorithms to demodulate BPSK, QPSK, 8-PSK and other M-PSK modulations.

To reduce the number of implemented schemes the following way is used in our project:
- calculate LLRs (soft decision)
- map LLR to bits according to the sign of LLR (inverse of NRZ) 

So, this works. We guess the complexity issues are not the critical part due to hard output demodulators are not so popular. This phenomenon depends on channel decoders properties: e.g., Convolutional codes, Turbo convolutional codes and LDPC codes work better with LLR.

## Why is Approximate LLR calculation algorithm default?

<img src="https://external-preview.redd.it/bBWrWgR_QzrrrDK1u00Vxs3Il6PTMWFqjD8_jhc1fo4.png?auto=webp&s=5ec63899cf5cb0686b8d5078c11ed6cf27d9ecd9" width="500" />

The decision is based on [this simulation](https://www.mathworks.com/matlabcentral/fileexchange/72392-exact-vs-approximate-llr-calculation?s_tid=prof_contriblnk). 

Fortunately, this way allows outperforming of the [scikit-commpy (0.4.0)](https://github.com/veeresht/CommPy) implementation.

``` python
# pip install scikit-commpy
import commpy.modulation as modulation
from ModulationPy import *
import time

N = int(1e4)
Nc = int(1e4)

'''
Our implementation
'''
l = PSKModem(4, np.pi/3, sym_map='Gray', in_type='Binary')
t = []
td = []
msg = np.random.randint(0, 2, N)
for counter in range(Nc):
    t1 = time.time()
    m = l.modulate(msg)
    t2 = time.time()
    t.append(t2 -t1)
    t1 = time.time()
    l.demodulate(m)
    t2 = time.time()
    td.append(t2 -t1)
print("\n Modulation:")
print(np.mean(np.array(t)))
print("\n Demodulation:")
print(np.mean(np.array(td)))

>>> Modulation:
>>> 0.013228343820571899
>>>
>>> Demodulation:
>>> 0.007573961901664734

'''
scikit-commpy
'''
l = modulation.PSKModem(4)
t = []
td = []
msg = np.random.randint(0, 2, N)
for counter in range(Nc):
    t1 = time.time()
    m = l.modulate(msg)
    t2 = time.time()
    t.append(t2 -t1)
    t1 = time.time()
    l.demodulate(m, demod_type='soft')
    t2 = time.time()
    td.append(t2 -t1)
print("\n Modulation:")
print(np.mean(np.array(t)))
print("\n Demodulation:")
print(np.mean(np.array(td)))

>>> Modulation:
>>> 0.010023125553131104
>>> 
>>> Demodulation:
>>> 0.19362995917797088
```

The simulation was done in https://jupyter.org/try .