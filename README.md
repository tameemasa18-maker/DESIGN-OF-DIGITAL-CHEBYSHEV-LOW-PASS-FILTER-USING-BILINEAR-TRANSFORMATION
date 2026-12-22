# DESIGN OF DIGITAL CHEBYSHEV LOW PASS FILTER USING BILINEAR TRANSFORMATION

# AIM:
To design a digital Chebyshev low pass filter using the bilinear transformation method in MATLAB satisfying the following constraints:

0.8≤∣H(ω)∣≤1.0;0≤ω≤0.2π

∣H(ω)∣≤0.2;0.32π≤ω≤π
Assume sampling period T=1second.

# APPARATUS REQUIRED :

MATLAB software
  
Computer system
  
Given Specifications

Passband edge frequency:

ω_p=0.2π

Stopband edge frequency:

ω_s=0.32π

Passband ripple:

A_p=-20〖log⁡〗_10 (0.8)≈1.94" dB"

Stopband attenuation:

A_s=-20〖log⁡〗_10 (0.2)≈13.98" dB"

Sampling period:

T=1" second"

# Theory:

Chebyshev filters provide a sharper transition between passband and stopband compared to Butterworth filters but allow ripples in the passband (Type-I).
The bilinear transformation converts an analog filter into a digital filter using:

s=2/T  (1-z^(-1))/(1+z^(-1) )

Frequency pre-warping is required to compensate for frequency warping introduced by bilinear transformation.
Steps involved:
Prewarp the digital frequencies.
Design an analog Chebyshev filter.
Convert it into a digital filter using bilinear transformation.
Plot magnitude and phase response.

# ALGORITHM :

1)Specify passband and stopband edge frequencies.

2)Convert digital frequencies into analog frequencies using pre-warping.

3)Calculate filter order using Chebyshev approximation.

4)Design analog Chebyshev low pass filter.

5)Convert analog filter to digital filter using bilinear transformation.

6)Plot frequency response using freqz.

7)Verify that the designed filter meets the given constraints.

# MATLAB CODE :
<img width="720" height="1280" alt="41c75745-cf6e-4190-a937-b37e999fe039" src="https://github.com/user-attachments/assets/35166fa3-6c60-4bdd-9eb8-75976b55c4c0" />
<img width="720" height="1280" alt="37230f64-2afe-4d49-b5f1-848a4a09afb4" src="https://github.com/user-attachments/assets/b78e11eb-4ea8-43da-8a5b-75c3d93755f8" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="3a721647-7559-4549-8a77-088026fd0dc1" src="https://github.com/user-attachments/assets/763ef418-3840-44ee-b988-57aca3c7cfab" />
<img width="720" height="1280" alt="2a460e01-eb9e-4798-a444-9e3ad3800140" src="https://github.com/user-attachments/assets/a326fcd5-f8e0-4063-ae58-79d363981aa0" />

# RESULT:
A digital Chebyshev low pass filter satisfying the given specifications was successfully designed using the bilinear transformation method and its frequency response was verified using MATLAB.
