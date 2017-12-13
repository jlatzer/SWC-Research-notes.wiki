## Basic steps are as follows: 
* download ambertools from http://ambermd.org/AmberTools16-get.html (you must register)
* extract the content of ambertools and put the folder in a convenient location (for this wiki I will assume you have amber14 and will install in /home/latzer/amber14) 
* go to the directory /home/latzer/amber14, simply type cd /home/latzer/amber14 in the terminal 
* now you need to configure and install amber tools
     1. type _./configure gnu_    make sure to observe that this runs through without any issues 
     2. type _make install_       again make sure all programs compile, this might easily take ~10min 

## Things that might go wrong 
* Amber tools and gfortran 7.2 seems bugged, prefer to use gfortran 8 if you run ubuntu 17.10 version. To install gfortran 8 use https://www.scivision.co/install-latest-gfortran-on-ubuntu/ and do the following
     1. add Ubuntu-test PPA  type _sudo add-apt-repository ppa:ubuntu-toolchain-r/test_  followed by _sudo apt update_
     2. install gfortran 8   _sudo apt install gfortran-8_
