These are the main steps and output products of the default Cross-Calibration done by `MeerKATHI`.
 
1. **Delay calibration** (not always necessary)
    
    Estimates antenna based time delays of bandpass calibrator for each scan. **output**: `meerkathi_prefix_1gc1-K0-delay.png`


2. **Bandpass calibration**
 
    Estimates antenna based gains per frequency channel of bandpass calibrator. **output**: `meerkathi_prefix_1gc1-B0-bandpass-amp.png`


3. **Gain & Flux calibration**

    3.1. **Gain_cal_flux**
         Estimates antenna based gains of flux calibrator. **output**: `meerkathi_prefix_1gc1-G0-fcal_gain-amp.png`

    3.2. **Gain_cal_gain**
         Estimates gains of gain calibrator on an arbitrary amplitude scale. **output**: `meerkathi_prefix_1gc1-G0-gain-amp.png`. Also solutions of flux calibrator are plotted.

    3.3. **Transfer_flux_scale**
         Bootstraps amplitude solutions of flux calibrator over gain calibrator **output**: `meerkathi_prefix_1gc1-F0-gain-amp.png`.

