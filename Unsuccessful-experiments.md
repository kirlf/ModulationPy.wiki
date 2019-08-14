<img src="https://www.awakeningfromalzheimers.com/wp-content/uploads/2017/03/kid-scientist-800x534.jpg" width="500" />

## Fast QPSK modem

Based on the results of [this MatLab simulation](https://gist.github.com/kirlf/8b5fddd2feec6d666de90c39abd60f54) I made a suggestion that something like this will take a park in python also.

For this the following methods of the **PSKModem** were implemented:

``` python
def __fast_qpsk_mod(self, s):
    m = (int(s[::2])*(-2)+1)*np.cos(np.pi/4)+1j*(int(s[1::2])*(-2)+1)*np.sin(np.pi/4)
    return m   

def __fast_qpsk_demod(self, x):
    LLR = []
    for inx in x:
        re =  (-( np.real(inx) - np.cos(np.pi/4))**2 ) - ( -(np.real(inx) + np.cos(np.pi/4))**2 )
        im =  (-( np.imag(inx) - np.sin(np.pi/4))**2 ) - ( -(np.imag(inx) + np.sin(np.pi/4))**2 )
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