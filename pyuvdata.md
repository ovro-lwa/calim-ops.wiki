1. Clone [pyuvdata](https://github.com/RadioAstronomySoftwareGroup/pyuvdata)
2. Create a new conda environment based on an environment yml file: <br/>
```
mamba env create -f pyuvdata/environment.yml
mamba activate pyuvdata
```
3. ```conda install -c conda-forge gxx_linux-64```
4. From the pyuvdata top-level directory, ```pip install .```
5. ```python setup.py build_ext --inplace``` <br/>
This solves an issue where attempting to import pyuvdata produces error "ImportError: cannot import name '_utils' from partially initialized module 'pyuvdata' (most likely due to a circular import)"