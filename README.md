# EXPT-4-GENERATION-AND-DETECTION-OF-FM
Generation and detection of Frequency Modulation (FM) using SCILAB. Demonstrates FM signal generation by varying the carrier frequency according to the message signal and recovering the original message signal using frequency demodulation. Includes simulation and waveform analysis.
# AIM: 
To write a program for Frequency Modulation and Demodulation using SCILAB and to observe 
and measure the frequency deviation and the modulation index of FM. 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB 
# THEORY: 
Frequency modulation is a type of modulation in which the frequency of the high frequency 
(carrier) is varied in accordance with the instantaneous value of the modulating signal. 
FREQUENCY DEVIATION f and MODULATION INDEX m f : 
The frequency deviation f represents the maximum shift between the   modulated signal 
frequency, over and under the frequency of the carrier. 
We define modulation index m f  the ratio between f and the modulating frequency 
m=  f / fm 
# FREQUENCY MODULATION GENERATION: 
The circuits used to generate a frequency modulation must vary the frequency of a high 
frequency signal (carrier) as function of the amplitude of a low frequency signal (modulating signal). In 
practice there are two main methods used to generate FM. 
# Algorithm 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the modulating signal. 
 Beta: Modulation index, which controls the extent of frequency deviation. 
2. Generate Signals: 
 modulating_signal: Sinusoidal signal used for modulation. 
 carrier_signal: The high-frequency carrier signal. 
 modulated_signal: FM modulated signal calculated by varying the carrier frequency according 
to the modulating signal. 
3. FM Modulation: 
 Modulated_signal is obtained by modulating the carrier signal with the modulating signal. 
4. FM Demodulation: 
 Differentiation: Computes the derivative of the modulated signal to extract frequency 
variations. 
 Envelope Detection: Takes the absolute value to retrieve the envelope of the signal. 
 Low-pass Filtering: Applies a Butterworth low-pass filter to smooth the envelope and recover 
the original modulating signal. 
5. Visualization: 
 Plots the modulating signal, carrier signal, FM modulated signal, and demodulated signal for 
analysis. 
# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 

# TABULATION 
<img width="1600" height="1258" alt="image" src="https://github.com/user-attachments/assets/9e94ad2b-86ed-4094-99a6-c6984f753799" />

# CALCULATION 
<img width="1148" height="1486" alt="image" src="https://github.com/user-attachments/assets/4fa76fd1-cf93-4d06-b30f-e876383b5651" />
<img width="994" height="1600" alt="image" src="https://github.com/user-attachments/assets/62d3c5ca-b1dd-4b12-b948-1e3c603a9a8b" />


# MODEL GRAPH 
<img width="1030" height="1600" alt="image" src="https://github.com/user-attachments/assets/4a3fb1df-7460-4627-b248-2fcb1894fb2e" />

# RESULT
<img width="1030" height="1600" alt="image" src="https://github.com/user-attachments/assets/eba285a6-00fc-4764-b293-b2238ce676d5" />
