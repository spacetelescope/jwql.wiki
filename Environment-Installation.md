Notes on how we created the environment for JWQL

0. Log into virtual machine
1. Log into administrative account
2. Install miniconda (python 3.6):
   copy link address from download page
   wget on link address to miniconda download
   Run installer script, change permissions to make executable first
   ./Miniconda3-latest-Limux-x86_64.sh
   install in /home/jwqladm/miniconda3
3. Add conda to our path
   Edit .bashrc
   add export path that miniconda specified
4. Create environment: conda create -n jwqldev 
5. Create alias for activating environment
   jwqldev -> source activate jwqldev
6. Add statement to .bashrc to activate jwqldev upon login
7. Install additional packages: 
   numpy
   astropy
Next time:
   Show how to export environment to a yaml file 
