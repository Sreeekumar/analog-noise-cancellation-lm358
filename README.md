# Analog Noise Cancellation using LM358

## Overview
An analog circuit designed to suppress 50 Hz mains interference using LM358 op-amp and an active Twin-T notch filter. The system improves signal quality without digital processing.

## Features
- 50 Hz noise suppression using notch filter  
- Signal conditioning (amplification and inversion)  
- Single supply operation with virtual ground  

## Components / Technologies
- LM358 Op-Amp  
- Resistors and Capacitors  
- Power Supply (+12V)  
- CRO (for testing)  

## Working
The input signal passes through a Twin-T notch filter tuned to 50 Hz, which attenuates unwanted noise. The signal is then conditioned using op-amp stages to produce a cleaner output.

## Output

### Circuit Setup
![Setup](images/setup.png)

### CRO Output
![Output](images/output.png)

## Applications
- Audio systems  
- Signal processing circuits  
- Measurement systems  

## Future Improvements
- Adjustable frequency filtering  
- PCB implementation  
