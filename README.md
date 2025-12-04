# AM_MODULATION_USING_PYTHON
---
Aim:

To implement and analyze amplitude modulation (AM) using Python's NumPy and Matplotlib libraries. 

---
Apparatus Required

1.	Software: Python with NumPy and Matplotlib libraries
2.	Hardware: Personal Computer

  ---
  
Theory

Amplitude Modulation (AM) is a technique used in electronic communication, most commonly for transmitting information via a radio carrier wave. In AM, the amplitude (strength or level) of the carrier wave is varied in proportion to the instantaneous amplitude of the message (modulating) signal, while the frequency and phase of the carrier remain constant.

---

Algorithm


1.Initialize Parameters: Set the values for carrier frequency, message frequency, carrier amplitude, message amplitude, sampling frequency, frequency deviation, and signal duration.
2..Generate Time Axis: Create a time vector based on the total signal duration and sampling frequency.
3.Generate Message Signal: Define the message signal as a cosine wave representing the input information.
4.Compute the Integral of the Message Signal: Calculate the cumulative integral of the message signal over time.
5.Generate FM Signal: Use the modulation parameters and the integrated message signal to create the frequency-modulated signal.
6.Generate Carrier Signal: Define the carrier signal using the carrier frequency and amplitude for comparison.
7.Plot the Signals: Use Matplotlib to plot the message signal, carrier signal, and frequency-modulated signal on separate subplots.

---

Program
~~~
import numpy as np
import matplotlib.pyplot as plt

Am, Ac = 5.2, 10.4
fm, fc = 424, 4240
fs = 424000

t  = np.arange(0, 2/fm, 1/fs)
m  = Am * np.cos(2*np.pi*fm*t)
c  = Ac * np.cos(2*np.pi*fc*t)
am = (Ac + m) * np.cos(2*np.pi*fc*t)

plt.subplot(3,1,1); plt.plot(t,m);
plt.subplot(3,1,2); plt.plot(t,c);
plt.subplot(3,1,3); plt.plot(t,am);
plt.tight_layout(); plt.show()
~~~

---

Output Waveform

<img width="630" height="469" alt="image" src="https://github.com/user-attachments/assets/a95ca63d-0ad4-458f-89df-8f1d66f31e5d" />

---

Tabular Column

<img width="727" height="1109" alt="image" src="https://github.com/user-attachments/assets/7c150e6c-20a0-4017-8047-fcf9ea4b9c3a" />


---

Result


The message signal, carrier signal, and amplitude modulated (AM) signal are displayed in separate plots. The AM signal clearly shows variations in amplitude corresponding to the instantaneous amplitude of the message signal, demonstrating the principle of amplitude modulation.
