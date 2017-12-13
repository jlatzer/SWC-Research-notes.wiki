## Basic steps are as follows: 
* download ambertools from http://ambermd.org/AmberTools16-get.html (you must register)
* extract the content of ambertools and put the folder in a convenient location (for this wiki I will assume you have amber14 and will install in /home/latzer/amber14) 
* go to the directory /home/latzer/amber14, simply type cd /home/latzer/amber14 in the terminal 
* now you need to configure and install amber tools
     1. type _./configure gnu_    make sure to observe that this runs through without any issues 
     2. type _make install_       again make sure all programs compile, this might easily take ~10min
 
IMPORTANT - in order to run amber programs your shell needs to know where amber software is installed, i.e. you need to set the amberhome environment. To do so simpy go to your home directory and edit your .bashrc file (note that this file is hidden, so you won't see it with a simple ls command). Add the following lines (first line is a comment) to the end of your .bashrc file

_# amber variables_ `<br />`
_source ~/amber14/amber.sh _


## Things that might go wrong 
* Amber tools and gfortran 7.2 seems bugged and will not always install cleanly, prefer to use gfortran 8 if you run ubuntu 17.10 version. To install gfortran 8 use https://www.scivision.co/install-latest-gfortran-on-ubuntu/ and do the following
     1. add Ubuntu-test PPA  type _sudo add-apt-repository ppa:ubuntu-toolchain-r/test_  followed by _sudo apt update_
     2. install gfortran 8   _sudo apt install gfortran-8_
