Notes on how we created the environment for `jwql`

1. Log into virtual machine
2. Log into administrative account
3. Install miniconda (python 3.6) (https://conda.io/miniconda.html):
   - copy link address from download page
   - `wget` on link address to miniconda download
   - Add executable permission to the newly downloaded file (i.e. `chmod 774 Miniconda3-latest-Limux-x86_64.sh`)
   - Run installer script (`./Miniconda3-latest-Limux-x86_64.sh`)
4. Add `conda` to our `path`
   - Edit `.bashrc`
   - add `export path` that miniconda specified
5. Create environment: `conda create -n jwqldev` 
6. Create alias for activating environment: `alias jwqldev='source activate jwqldev'`
7. Add statement and end of `.bashrc` to activate `jwqldev` upon login
8. Install any additional packages that are needed (e.g. `numpy`, `astropy`, etc.)

Next time:
   Show how to export environment to a yaml file 
