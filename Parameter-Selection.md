### Threshold

The core of the technique is to apply a smoothing disk filter to a B&W image, and then to snap all the grey pixels back to either black or white. This is done by selecting a threshold, above which a gray pixel is snapped to white. This causes exposed corners to regress faster and become smooth, and recessed corners to regress slower. Below are some 1s and 6s regressions of the complex fuel grain done with 1s steps, using different thresholds.

<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/threshold_sweep_1s_full.png" width="300"/>
<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/threshold_sweep_1s_zoom1.png" width="300"/>
<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/threshold_sweep_1s_zoom2.png" width="300"/>

<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/threshold_sweep_6s_full.png" width="300"/>
<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/threshold_sweep_6s_zoom1.png" width="300"/>
<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/threshold_sweep_6s_zoom2.png" width="300"/>

### Resolution

There is a tradeoff between runtime (lower resolution is faster) and accuracy (presumably higher resolution is more accurate).  How much resolution is enough?  Here are some plots indicating that there is very little difference in opening area between 4095 and 8191, and even less between 16383 (see the dt=0.5s, Th=0 plot).

<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/resolution_plot_0p5s_0p00.png" width="300"/>
<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/resolution_plot_0p5s_0p35.png" width="300"/>

### Time Step

The timestep used for regression, dt, is not a simple tradeoff. Smaller dt should in principle be more accurate, and it also happens to run faster up to a point. Runtime appears to be minimized by a dt of about 0.5s, with higher resolution benefitting from smaller disk filters (ie, even lower dt is beneficial), and lower resolution bitmaps benefitting from fewer iterations to burn-through (ie, dt even higher than 0.5s is benefitical).

It is important to note that dt and the threshold interact in determining how much smoothing of corners takes place (higher threshold and smaller dt both cause more smoothing). Again, without a physical FG to compare against it is hard to know which settings are most accurate. From a port area point of view, it appears that minimizing runtime coincides with maximizing regression rate (which makes sense--fewer regression steps is good). 

<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/dt_area_plot.png" width="300"/>
<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/dt_boundary_plot.png" width="300"/>

<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/dt_area_plot_2047.png" width="300"/>
<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/dt_boundary_plot_2047.png" width="300"/>