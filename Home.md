Welcome to the shs4py wiki!

SHS4py is the python package of the optimizer of a scaled hypersphere search method[1][2].

[1] Ohno, K.; Maeda, S. Chem. Phys. Lett. 2004, 384 (4–6), 277–282.  
[2] Maeda, S.; Ohno, K. Chem. Phys. Lett. 2005, 404 (1–3), 95–99.

When you use this script, please refer next article.

[Mitsuta, Yuki, and Yasuteru Shigeta. "Analytical Method Using Scaled Hypersphere Search for High-dimensional Metadynamics Simulations." Journal of Chemical Theory and Computation (2020).](https://pubs.acs.org/doi/10.1021/acs.jctc.0c00010)

# Environment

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

# Function

SHS4py.SHSearch(f, grad, hessian,  
&emsp;importinitialpointQ = True, initialpoints = None, initialTSpoints = [],  
&emsp;SHSrank = 0, SHSroot = 0, SHSsize = 1, SHScomm = None, optdigTH = False,  
&emsp;eigNth = - 1.0e30, const = False)

parameters:  
**f** : function to calculate potential as f(x)  
**grad**	: function to calculate gradient as grad(x)  
**hessian**	: function to calculate hessian as hessian(x)  
**importinitialpointQ**: if true, initial points are imported from "%s/jobfiles_meta/initialpoint.csv"%const.pwdpath  
**initialpoints**	: initial points of EQ optimizations  
**initialTSpoints** : initial points of TS optimizations  
**SHSrank**	: rank of MPI    
**SHSroot**	: root rank of MPI  
**SHScomm**	: communicate class of mpi4py  
**optdigTH** : the threshold of potential  
&emsp;(in metadynamics calculation, the area f(x) < optdigTH as confidence)  
**eigNth**	: threshold of eigen value of hessian on EQ and TS point  
&emsp;because the points that have small eigen valule, which mean the plain area, cannot apply SHS  
**const**	: class of constants  

# Test Calculation
(1) Styblinski–Tang function  
https://www.sfu.ca/~ssurjano/stybtang.html  
<img src="https://latex.codecogs.com/gif.latex?f({\bf x})=1/2\sum^d_{i=1}(x_i^4 - 16x_i^2+5x_i)" />  
(2) Six Hump Camel  
https://www.sfu.ca/~ssurjano/camel6.html  
<img src="https://latex.codecogs.com/gif.latex?f(x_1,x_2)=(4 -2.1 x_1^2+x_1^4/3) x_1^2+x_1 x_2 +(-4+4x_2^2)x_2^2" />  
(3) sin cross sin  
<img src="https://latex.codecogs.com/gif.latex?f({x_1,x_2})=\sin(\pi x_1)\sin(\pi x_2)" />  

Here we try to calculate Stybinski–Tang function. At first, please put the SHS4py package to the path that can import it.
```
$cp -r /path/to/SHS4py/ ./
$mkdir CONTROL/ 
$cp /path/to/SHS4py/sample/StyblinskiTang.py ./
$ls 
  CONTROL/	Styblinski_Tang.py*	SHS2py/	
$./Styblinski_Tang.py
```
After the calculation, the result is placed in a directory `jobfiles_meta`.
```
$ls 
  CONTROL/	Styblinski_Tang.py*	
  SHS4py/		jobfiles_meta/
$cd jobfiles_meta/
$ls
  ./       EQ0002/  TS0001/   TS0004/           eqlist.csv
  ../      EQ0003/  TS0002/   connections.csv   tslist.csv
  EQ0001/  EQ0004/  TS0003/   constants.txt
```
The result of calculation is shown in `eqlist.csv`, `tslist.csv` and `connections.csv`. The reaction path network can construct the data in `connections.csv`.

# Metadynamics
To analyze the result of a metadynamics simulation, the result file (HILLS) and setting file (./plumed.dat)
```
$cp /path/to/metadynamics/HILLS ./
$cp /path/to/metadynamics/plumed.dat ./
$cp -r /path/to/SHS4py ./
$mkdir CONTROL/ 
$cp SHS4py/run.py ./
$./run.py
```
If you want to use MPI4PY to parallelize your calculation, set `constC.calc_mpiQ = True` in `run.py` and 
```
$mpirun -np ((number of process)) ./run.py
```
If you want to use Cython to accelerate your calculation, set `constC.cythonQ = True` in `run.py` and compile 
```
$cd SHS4py
$sh ./cythonsetup.sh
```
If you want to use cupy to accelerate by using GPGPU, set `constC.calc_cupyQ = True` in `run.py`.

In addition, SHS4py can parallelize for SHS in each EQ points, which is the most efficient parallelize method. For example, if you want to parallelize 4 jobs, you use a bash script like as...
```bash
#!/usr/bin/bash
for i in 1 2 3 4
do
    ./run.py &
done
wait
```
The calculation can suspend in the middle of SHS calculations. You can stop a calculation of `EQ****` file to add `jobfiles_meta/EQ****/exit.txt`.
```
$cd jobfiles_meta/EQ****
$touch exit.txt
```
 If the job is killed in the middle of the SHS calculation, remove `jobfiles_meta/*/running.txt` and restart it.