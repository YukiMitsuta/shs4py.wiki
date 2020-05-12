Welcome to the shs4py wiki!

SHS4py is the python package of the optimizer of a scaled hypersphere search method[1][2].

[1] Ohno, K.; Maeda, S. Chem. Phys. Lett. 2004, 384 (4–6), 277–282. 

[2] Maeda, S.; Ohno, K. Chem. Phys. Lett. 2005, 404 (1–3), 95–99.

Please wait for a publication about this method.

**Environment**
At first, next package is required to use SHS4py;

numpy 1.18.1

scipy 1.4.1

fasteners 0.15


In addition, next packages are required to accelerate the calculations.

cython 0.29.15

In calculations of free energy surfaces of metadynamics, further accelerations can be applied. 
If your workstation has MPI multiprocessing, you can use multithread calculation by using next package.

mpi4py 3.0.3

Furthermore, you can use GPGPU acceleration by using next package.

cupy 6.0.0
