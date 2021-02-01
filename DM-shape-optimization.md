## Deformable mirror optimization
DM is optimized via stochastic parallel gradient descent (SPGD) algorithm using a PSF quality metric in both views simultaneously. The following example shows how fluorescent bead images (PSFs) in the two views change over iterations. 

![Fig.3: PSF optimization example.](https://github.com/nvladimus/daoSPIM/blob/master/dm_optimization/2020-02-18_optimization_examples/2020-02-18_run3_processed/ROIs_run3_normalized_both_views_scb2um_w600_20Hz.gif)

Full source code is available at [dm_optimization](https://github.com/nvladimus/daoSPIM/tree/master/dm_optimization). The total run time of such optimization is 2-3 minutes, limited by the camera frame rate and speed of computations.