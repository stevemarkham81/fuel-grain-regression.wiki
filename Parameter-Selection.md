### Threshold

The core of the technique is to apply a smoothing disk filter to a B&W image, and then to snap all the grey pixels back to either black or white. This is done by selecting a threshold, above which a gray pixel is snapped to white. This causes exposed corners to regress faster and become smooth, and recessed corners to regress slower. Below are some 1s and 6s regressions of the complex fuel grain done with 1s steps, using different thresholds.

<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/threshold_sweep_1s_full.png" width="300"/>
<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/threshold_sweep_1s_zoom1.png" width="300"/>
<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/threshold_sweep_1s_zoom2.png" width="300"/>

<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/threshold_sweep_6s_full.png" width="300"/>
<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/threshold_sweep_6s_zoom1.png" width="300"/>
<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/threshold_sweep_6s_zoom2.png" width="300"/>