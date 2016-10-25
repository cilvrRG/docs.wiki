## Installing Torch locally

Add these lines to you `.bashrc`

    CC=gcc
    CXX=g++

Load necessary modules

    module load gcc-4.9
    module load OpenBLAS
    module load cuda-7.5

Clone torch code and install it 

    git clone git@github.com:torch/distro.git ~/torch
    cd ~/torch && ./install.sh