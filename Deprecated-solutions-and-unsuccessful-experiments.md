## #1 Phase rotation pi/4

When I start to learn digital modulation schemes the most favourite type for me was QPSK:

1) This has the same BER performance as the BPSK, but twice larger throughput.
2) This has better BER performance in comparison with 8-PSK and therefore, QPSK is one of the basic modulation schemes in weak channels (I've started from study satellite communication and therefore this issue was critical for me).

One of the most popular phase rotations for QPSK is pi/4 due to in this case symbols are symmetric and they are easily generated using I/Q modulation techniques because summing I and Q signals that are either inverted or non-inverted results in these four phase shifts.

<img src="https://habrastorage.org/webt/cw/ov/4t/cwov4twgfg88j_jvidl_lbmw7yu.png" width="500" />

However, then I've changed the opinion little bit, and decided to make implementation as universal as possible. So, for BPSK and 8-PSK pi/4 rotation seems slightly unnatural:

<img src="https://habrastorage.org/webt/z3/z5/eq/z3z5eq1reybt0ntapitjovxrqkg.png" width="500" />

<img src="https://habrastorage.org/webt/ob/eg/4m/obeg4mzhzxtbdrno1t2pzkjdcwq.png" width="500" />

Therefore, the decision is to set up of phase rotation into neutral value 0.

## #2 Fast QPSK modem

Based on the results of [this MatLab simulation](https://gist.github.com/kirlf/8b5fddd2feec6d666de90c39abd60f54) I made a suggestion that something like this will take a park in python also.

For this the following methods of the **PSKModem** were implemented:

``` python
def __fast_qpsk_mod(self, s):
    m = (int(s[::2])*(-2)+1)*np.cos(np.pi/4)\
    	+1j*(int(s[1::2])*(-2)+1)*np.sin(np.pi/4)
    return m   

def __fast_qpsk_demod(self, x):
    LLR = []
    for inx in x:
        re =  (-( np.real(inx) - np.cos(np.pi/4))**2 ) \
        	- ( -(np.real(inx) + np.cos(np.pi/4))**2 )
        im =  (-( np.imag(inx) - np.sin(np.pi/4))**2 ) \
        	- ( -(np.imag(inx) + np.sin(np.pi/4))**2 )
        LLR.append(float(re))
        LLR.append(float(im))
    return np.array(LLR)          
``` 

These methods were called when **PSKModem(4, np.pi/4, sym_map='Gray', in_type='Binary')** .

However, the tests show that this way even slower:

```python
from ModulationPy import *
import time

N = int(1e4)
Nc = int(1e4)

l = PSKModem(4, np.pi/4, sym_map='Gray', in_type='Binary')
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
print("Modulation:\n")
print(np.mean(np.array(t)))
print("\n Demodulation:\n")
print(np.mean(np.array(td)))

>>> Modulation:
>>>
>>> 0.03592085640430451
>>>
>>> Demodulation:
>>>
>>> 0.04920701501369476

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
print("Modulation:\n")
print(np.mean(np.array(t)))
print("\n Demodulation:\n")
print(np.mean(np.array(td)))

>>> Modulation:
>>>
>>> 0.00992710177898407
>>>
>>> Demodulation:
>>>
>>> 0.004950046133995056
``` 

So, this feature will be deprecated until the release.

<img src="https://www.awakeningfromalzheimers.com/wp-content/uploads/2017/03/kid-scientist-800x534.jpg" width="500" />
