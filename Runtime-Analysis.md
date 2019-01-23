On my 2014-era Mac Mini hardware, LinuxMint 18, Octave 4.2.2, the complex fuel grain regression run-times for various resolutions and target_dts are shown below:

<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/runtime_analysis.png" width="400"/>

Notice the ~16x increase in runtime per iteration when moving from ~1000 pixels per side to ~2000 pixels per side. This makes some intuitive sense, since doubling the line resolution quadruples the overall resolution as well as quadrupling the size of the disk filter used for regression.

This gives us a clue about one potential speed-up--use shorter dt values. Cutting dt in half will reduce the regression size at each step (in pixels) by half, but will double the number of steps required to reach burn-through. BUT, since the disk filter will cover one fourth as many pixels, even twice as many iterations should still run much faster. Indeed, the plot above shows roughly a factor of 4 reduction in runtime per iteration when dt is 0.5s compared to 1.0s.  However, the result of the regression with the shorter dt is not identical, as shown here:

![Comparison of Regression Results for Different dt values](https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/dt_comparison.png)

The solid lines are the regressed fuel grain boundaries as computed with dt=1.0s, with a line plotted every 4s of cumulative time (ie, every 4th iteration). The dashed lines are the boundaries as computed with dt=0.5s (this time plotting only every 8th iteration).

Intuitively, it makes sense that the "smoothing" would be larger for the larger dt. Without a physical fuel grain to compare to, it is not clear which dt is more accurate, so for practical purposes we might choose the shorter dt. How short dt can get before the results definitely look "wrong" is still open.

In order to make the regression more physically accurate, a threshold is used during the image processing step. In order to maintain the desired regression rate when using a threshold, the disk filter's radius is increased, which naturally will slow down the process. So, while the threshold isn't always flexible (since it determines physical accuracy) a smaller threshold will run faster than a large one.

For most real-world fuel grain geometries, we can rely on the symmetry of the geometry to reduce image size by 4x. If we apply the filter to the top left quadrant of the image and then reconstruct the full image afterward, we get nearly identical results. We need to use the "symmetric" option on imfilter instead of "replicate" as we had used at first:

<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/quartered_approach_comparison_replicate.png" width="500"/>

<img src="https://github.com/stevemarkham81/fuel-grain-regression/blob/master/img/quartered_approach_comparison_symmetric.png" width="500"/>

Note the slight difference in the "replicate" image at x=0cm and also at y=0cm, which is where the boundary line crosses the quadrant edge. By using "symmetric" padding the difference is eliminated.

