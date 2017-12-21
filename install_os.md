# Installation #

## Prerequisites ##

**Debian (version tested 9.2.1) and Ubuntu (version tested 16.04.3)** 

To build and install Cingulata, you will need to have installed the following packages:

* flint
* libxml2-dev, libpugixml-dev and libreadline-dev
* cmake
* mercurial
* libboost-program-options-dev and libboost-graph-dev

To install the above common packages, run on the command line:
```
#!shell

sudo apt-get install libflint-dev libmpfr-dev

sudo apt-get install libxml2-dev
sudo apt-get install libpugixml-dev
sudo apt-get install libreadline-dev

sudo apt-get install cmake

sudo apt-get install mercurial

sudo apt-get install libboost-program-options-dev 
sudo apt-get install libboost-graph-dev 

```
In order to be sure that your list of packages is up-to-date, we recommend you to do:

```
#!shell

sudo apt-get update
```

For the runtime, you will also need to install python3 modules networks and mpmath:

```
#!shell
sudo apt-get install python3-networkx
sudo apt-get install python3-mpmath

```

**Archlinux**

To build and install Cingulata, you will need to have installed the following packages:

* flint
* mpfr 
* libxml2 
* pugixml   
* cmake
* mercurial
* boost and  boost-libs


You can run  the following commands: 



```
#!shell

sudo pacman -S cmake
sudo pacman -S mpfr
sudo pacman -S flint

sudo pacman -S mercurial 
sudo pacman -S pugixml
sudo pacman -S libxml2
sudo pacman -S boost 
sudo pacman -S boost-libs 
sudo pacman -S xxd
```

For the runtime, you will also need to install python3 modules networks numpy and mpmath :


```
#!shell

sudo pacman -S python-networkx 
sudo pacman -S python-mpmath
sudo pacman -S python-numpy
sudo pacman -S python-pip
```



## Getting the sources ##
If you don't have yet installed git, use the following command Debian or Ubuntu :

```
#!shell


sudo apt-get install git
```

or use  the following command for Archlinux :


```
#!shell


sudo pacman -S git
```

You can clone the Cingulata repository with:

```
#!shell

 git clone https://github.com/CEA-LIST/Cingulata.git

```
## Compilation ##
After you retrieved Cingulata sources (with git) in a directory named cingulata:

* Go into 'cingulata' directory and make a new directory named 'build': 
```
#!shell

cd cingulata

mkdir build

```

* In the build folder, execute and compile:

```
#!shell
cd build/
cmake ..
make -j numCPU 

```
*Note that the 'numCPU' is a number (e.g. 4, 8, etc.) corresponding to the number of cores on which the compilation takes place.* 

This process builds the utility executables for generating keys, helper, packing encryption and decryption as well as the executable dyn_omp for the runtime.

## Run a test ##
Congratulations! If you arrived at this point, you successfully installed Cingulata and are ready to take at look at our examples for using it. Their input codes and the running shells are all situated in the tests/ directory. 


Let suppose now that you want to run your first test 'hello' and you are in 'cingulata' main directory. In order to do so, you should go to the corresponding directory from build/tests/: 

```
#!shell
cd build/tests/hello/
```
To execute (on Ubuntu, Debian or Archlinux):

```
#!shell
bash run.sh 
```
If all went well, you should obtain an execution trace similar to the one below:

```
#!shell
FHE key generation
0.07user 0.05system 0:00.13elapsed 97%CPU (0avgtext+0avgdata 10744maxresident)k
0inputs+1848outputs (0major+1515minor)pagefaults 0swaps
Input encryption
Command line arguments:
FHE parameters file fhe_params.xml
Public key file fhe_key.pk
Encrypting message [0] into file input/i_2.ct
Encrypting message [0] into file input/i_3.ct
Encrypting message [0] into file input/i_4.ct
Encrypting message [0] into file input/i_5.ct
Encrypting message [0] into file input/i_6.ct
Encrypting message [1] into file input/i_7.ct
Encrypting message [0] into file input/i_8.ct
Encrypting message [1] into file input/i_9.ct
Encrypting message [0] into file input/i_10.ct
Encrypting message [0] into file input/i_11.ct
Encrypting message [0] into file input/i_12.ct
Encrypting message [0] into file input/i_13.ct
Encrypting message [0] into file input/i_14.ct
Encrypting message [0] into file input/i_15.ct
Encrypting message [1] into file input/i_16.ct
Encrypting message [1] into file input/i_17.ct
Homomorphic execution...
Total execution time 3.73003 seconds
READ time 0.00483061 seconds, #execs 16
COPY time 0.0123769 seconds, #execs 109
XOR gates execution time 0.00137759 seconds, #execs 11
NOT gates execution time 0.000926291 seconds, #execs 26
AND gates execution time 2.05276 seconds, #execs 40
OR gates execution time 1.64261 seconds, #execs 32
WRITE time 0.00259171 seconds, #execs 8
Maximal number of simultaneously allocated ciphertexts 20
3.73user 0.00system 0:03.73elapsed 100%CPU (0avgtext+0avgdata 30600maxresident)k
0inputs+3008outputs (0major+7116minor)pagefaults 0swaps
Output decryption
8 

```
So the decrypted result is 8, since the test 'hello' performs a simple addition of two integers: 5 and 3! 

If you want to go further and see how you can write, parameter and execute a program using Cingulata, check our [tutorial page](tutorial_hello).