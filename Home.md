## Installing Torch locally

Load necessary modules (probably just add these lines to your `~/.bashrc`):

    module load gcc-4.9
    module load OpenBLAS
    module load cuda-7.0

Clone torch and install it:

    git clone https://github.com/torch/distro.git ~/torch --recursive
    cd ~/torch && ./install.sh

## Troubleshooting

**Important:** If you have already run `./install.sh`, you need to run `./clean.sh` before you try installing again. Otherwise the install script will still be using whichever compilers and stuff were in your path the first time you tried to install.