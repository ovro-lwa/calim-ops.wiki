```
cmake -DDATA_DIR=/opt/measures/ -DUSE_THREADS=ON -DBUILD_PYTHON3=OFF -DCMAKE_INSTALL_PREFIX=/opt/ -DBUILD_PYTHON3=ON ..
```
```
export CFLAGS="-std=c++11 -I/opt/include/ -L/opt/lib -I/usr/include/cfitsio/"
export LDFLAGS='-Wl,-rpath,/opt/lib'
pip install --user --no-binary python-casacore python-casacore
```