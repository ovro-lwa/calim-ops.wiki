1. Download the IDL tarball [here](http://scorpius.caltech.edu/software/IDL/8.8/). Note that this requires a password. Contact the Caltech Astronomy IT Manager or Ruby for credentials.
2. Untar:
   ```
   mkdir idl88-linux
   tar xf idl88-linux.tar.gz --directory idl88-linux
   cd idl88-linux
   ```
3. Run installation: ```./install.sh```. Install in ```/opt/devel/username/harris/```.
4. Update ```.bashrc``` with line ```. /opt/devel/username/harris/idl88/bin/idl_setup.bash```
5. At this point, running ```idl``` produces error "error while loading shared libraries: libtinfo.so.5: cannot open shared object file: No such file or directory". Solve by creating a symbolic link: ```ln -s /usr/lib64/libtinfo.so.6 /opt/devel/username/harris/idl88/bin/bin.linux.x86_64/libtinfo.so.5```
6. Now running ```idl``` produces error "Failed to acquire license." Run the license manager. Note that this requires X forwarding for the interactive GUI. <br/>
   * ```/opt/devel/username/harris/idl88/bin/harrislicense```<br/>
   * Select "license server" <br/>
   * Enter license server ```license02.astro.caltech.edu``` with default port