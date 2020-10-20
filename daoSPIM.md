# daoSPIM optical design
The purpose of daoSPIM system is imaging a sample inside microfluidic device using light-sheet illumination and dual-view detection .
The design allows simultaneous imaging from two directions (views) using a single camera sensor, by combining the two optical paths into one. This is achieved by using a knife-edge mirror (*M-prism*) between the arms. The figure below shows simplified arrangement in 3d (**a**), detailed optical layout (**b**), and a zoom-in of detection and excitation light rays as they pass through the glass coverslip (**c**, excitation shown from the right side).

![Fig.1: Optical layout](https://github.com/nvladimus/daoSPIM/blob/master/wiki/images/optical_train.svg). 

Due to the left-right symmetry of the optical train, images from both left and right objective are projected on the camera sensor *simultaneously* without any mechanical switching.

## Overlapping pupil space
The optical design puts the pupil planes of the two objectives in the same space, where an adaptive optics element (deformable mirror) can compensate aberrations in two views simultaneously, without any switching between them.

## Excitation path
Laser excitation beam enters the joined optical path via polychroic mirror *M-poly*. The light sheet is genarated by scanning the galvo mirror *M-scan*. The same galvo switches the illumination between left and right arm by adding constant bias to the scanning command. This is shown in animations below.
![Fig: Laser scanning and excitation switching 3D](https://github.com/nvladimus/daoSPIM/blob/master/wiki/images/excitation_switching3d_w600.gif)
![Fig: Laser scanning and excitation switching 2D](https://github.com/nvladimus/daoSPIM/blob/master/wiki/images/excitation-switching.gif)

## Deformable mirror optimization
DM is optimized via stochastic parallel gradient descent (SPGD) algorithm using a PSF quality metric in both views simultaneously. The following example shows how fluorescent bead images (PSFs) in the two views change over iterations. 

![Fig.3: PSF optimization example.](https://github.com/nvladimus/daoSPIM/blob/master/dm_optimization/2020-02-18_optimization_examples/2020-02-18_run3_processed/ROIs_run3_normalized_both_views_scb2um-w600-fr25Hz.gif)

(scalebar 2 um). Full code is available at [dm_optimization](https://github.com/nvladimus/daoSPIM/tree/master/dm_optimization) folder. The total run time of such optimization is 2-3 minutes, limited by the camera frame rate and speed of computations.


