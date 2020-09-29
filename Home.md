# daoSPIM optical design
The purpose of daoSPIM system is imaging a sample inside microfluidic device using light-sheet illumination and dual-view detection .
The design allows simultaneous imaging from two directions (views) using a single camera sensor, by combining the two optical paths into one. This is achieved by using a knife-edge mirror (*M-prism*) between the arms. The figure below shows simplified arrangement in 3d (a), detailed optical layout (b), and a zoom-in of detection and excitation light rays as they pass through the glass coverslip (c).

![Fig.1: Optical layout](https://github.com/nvladimus/daoSPIM/blob/master/wiki/images/optical_train.svg). 

Due to the left-right symmetry of the optical train, images from both left and right objective are projected on the camera sensor *simultaneously* without any mechanical switching.

## Overlapping pupil space
The optical design puts the pupil planes of the two objectives in the same space, where an adaptive optics element (deformable mirror) can compensate aberrations in two views simultaneously, without any switching between then.

## Excitation path
Laser excitation beam enters the joined optical path via polychroic mirror *M-poly* (Fig. 1c). The light sheet is genarated by scanning the galvo mirror *M-scan*. The same galvo switches the illumination between left and right arm by adding constant bias to the scanning command. This is shown in Fig.2 below.
![Fig.2: Laser scanning and excitation switching](https://github.com/nvladimus/daoSPIM/blob/master/wiki/images/excitation-switching.gif)


