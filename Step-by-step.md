### Install libraries

```
sudo apt install build-essential cmake libtiff-dev libxerces-c-dev mediainfo
```
UPD: don't use libopenjp2-7-dev, problems with the UHD

### Clone asdcplib and install it to 

```
git clone https://github.com/cinecert/asdcplib.git
```

### Build and install asdcplib to /usr/local

```
cd asdcplib
rm -rf build; mkdir -p build; cd build
cmake ..
make -j4
sudo make install
cd ..
```

### Clone libopenjp2 and install it to /usr/local

```
git clone https://github.com/uclouvain/openjpeg.git
cd openjpeg
rm -rf build; mkdir -p build; cd build
cmake ..
make -j4
sudo make install
cd ..
```

### Make symlinks

```
sudo ln -s /usr/local/lib/libkumu.so.2 /lib/x86_64-linux-gnu/libkumu.so.2
sudo ln -s /usr/local/lib/libasdcp.so.2 /lib/x86_64-linux-gnu/libasdcp.so.2
sudo ln -s /usr/local/lib/libas02.so.2 /lib/x86_64-linux-gnu/libas02.so.2
sudo ln -s /usr/local/lib/libopenjp2.so.7 /lib/x86_64-linux-gnu/libopenjp2.so.7
```

### Clone tjm

```
git clone https://github.com/kat-spb/tjm.git
cd tjm
```

### Build source

```
mkdir -p bin
cd src/
gcc -Wall -Wextra -o ../bin/j2c opj/convert.c opj/converttif.c filelist.c opj.c toj2c.c -lopenjp2 -ltiff
//g++ -Wall -Wextra -o ../bin/mxf filelist.c mxf.c tomxf.c -lkumu -lasdcp  --- not full solution
g++ -Wall -o ../bin/mxf mxf_tmp.cpp -lkumu -lasdcp -las02
g++ -Wall -Wextra -o ../bin/stream filelist.c opj.c opj/convert.c opj/converttif.c mxf.c stream.c -ltiff -lopenjp2 -lkumu -lasdcp -las02
cd ..
```

### Check that all libraries found

```
ldd bin/j2c
ldd bin/mxf
ldd bin/stream
```

### Prepare test data

```
mkdir -p data
cp ../DTC-HDR-TIF-f-ML7_0000000.tif data/
scripts/clone.sh data/DTC-HDR-TIF-f-ML7_0000000.tif data/input 0 10
mkdir -p data/input_j2k
bin/j2c -i data/input -o data/input_j2k
mkdir -p data/output_j2k
bin/mxf -i data/input_j2k -o data/output_j2k/output.mxf
```

### Check the result with mediainfo tool

```
mediainfo data/output_j2k/output.mxf
```