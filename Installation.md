## Prerequisites ##

**Debian (version tested 9.2.1) and Ubuntu (version tested 16.04.3)** 

To build and install Cingulata, you will need to have installed the following packages:

* flint
* libxml2-dev and libpugixml-dev
* cmake
* mercurial
* libboost-program-options-dev and libboost-graph-dev
* yad


In order to be sure that your list of packages is up-to-date, we recommend you to do:

```sh
sudo apt-get update
```

To install the above common packages, run on the command line:
```sh

sudo apt-get install libflint-dev libmpfr-dev

sudo apt-get install libxml2-dev
sudo apt-get install libpugixml-dev
sudo apt-get install libreadline-dev

sudo apt-get install cmake

sudo apt-get install mercurial

sudo apt-get install libboost-program-options-dev 
sudo apt-get install libboost-graph-dev 
sudo apt-get install yad
```


For the runtime, you will also need to install python3 modules networks and mpmath:

```sh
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
* yad (AUR package)


You can run  the following commands: 



```sh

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

```sh

sudo pacman -S python-networkx 
sudo pacman -S python-mpmath
sudo pacman -S python-numpy
sudo pacman -S python-pip
```

For yad, clone the [AUR repository](https://aur.archlinux.org/packages/yad/):

```sh
git clone https://aur.archlinux.org/yad.git
```

Go into the directory containing PKGBUILD, then execute:

```sh
makepkg -si
```

## Getting the sources ##
If you don't have yet installed git, use the following command Debian or Ubuntu :

```sh
sudo apt-get install git
```

or use  the following command for Archlinux :


```sh
sudo pacman -S git
```

You can clone the Cingulata repository with:

```sh
 git clone https://github.com/CEA-LIST/Cingulata.git
```
After you retrieved Cingulata sources (with git) in Cingulata directory, you have to install the submodule [CinguParam](https://github.com/CEA-LIST/CinguParam/wiki) which contains paramset database and permits to update it easily. 

* Go into 'Cingulata' directory to install [CinguParam](https://github.com/CEA-LIST/CinguParam/wiki) submodule: 

```sh
git submodule update --init --recursive
```



## Update the sources

To incorporate changes from Cingulata repository, type: 

```sh
git pull
```


## Compilation ##

* Make a new directory named 'build': 

```sh
cd Cingulata
mkdir build
```

* In the build folder, execute and compile:

```sh
cd build/
cmake ..
make 
```


This process builds the utility executables for generating keys, helper, packing encryption and decryption as well as the executable dyn_omp for the runtime.

### Default values

 * BKZ reduction model cost defaults to bkz_sieve. 
 * Required minimum security defaults to 128.

These values are CMake cache entries. You can modify them, in this way:

```sh
cmake .. -DMIN_SECU=192 -DMODEL=bkz_enum   
```

Database values are given at:
https://github.com/CEA-LIST/CinguParam/wiki#database-values


## selectParams.sh

* Location: runtime/fhe\_fv/script/
* Usage: The script is called during build phase.
* Goal: It permits to employ a parameter set in the database suited for three constraints:

  * multiplicative depth
  * BKZ reduction model cost 
  * required security level lambda

### Default value
There are two modes of selection : static (default value) and interactive. Both are described below.
The mode is hardcoded in selectParams.sh.
You can modify it manually.

### Static mode

If no parameter set is found with given constraints, it establishes the list of parameter sets in the database with:
* given multiplicative depth
* given bkz reduction cost model
* security level in the interval [lambda-8,lambda+56]

It picks a parameter set into it. If the list is empty, it switches to the interactive mode. 

### Interactive mode

If no parameter set is found with given constraints, it lets the user select with yad tool, a parameter set in the database. It is flexible, the user can modify the three constraints.

Additionally, it permits the database to be updated using the HEAD commit of the LWE-Estimator, if new version is available.  


## Run a test ##
Congratulations! If you arrived at this point, you successfully installed Cingulata and are ready to take at look at our examples for using it. Their input codes and the running shells are all situated in the tests/ directory. 


Let suppose now that you want to run your first test 'hello' and you are in 'Cingulata' directory. In order to do so, you should go to the corresponding directory from build/tests/: 

```sh
cd build/tests/hello/
```
To execute (on Ubuntu, Debian or Archlinux):

```sh
bash run.sh 
```
If all went well, you should obtain an execution trace similar to the one below:

```sh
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