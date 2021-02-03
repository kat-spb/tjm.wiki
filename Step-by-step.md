### Install libraries

```
sudo apt install build-essential cmake libtiff-dev libxerces-c-dev mediainfo apt-utils
```
UPD: don't use libopenjp2-7-dev, problems with the UHD

### Clone tjm

```
git clone https://github.com/kat-spb/tjm.git
cd tjm
```

### Clone asdcplib and install it to 

```
git clone https://github.com/cinecert/asdcplib.git
```

### Patch asdcplib with sources from tjm/asdcp

```
cd asdcplib/
patch -p1 < ../tjm/asdcp/0001-TCFrameRate.patch
patch -p1 < ../tjm/asdcp/0002-FloatTCFrameRate.patch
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

### Build TJM source

```
mkdir -p bin
cd src/
gcc -Wall -Wextra -o ../bin/j2c opj/convert.c opj/converttif.c filelist.c opj.c toj2c.c -lopenjp2 -ltiff
g++ -Wall -Wextra -o ../bin/mxf filelist.c mxf.c tomxf.c -lkumu -lasdcp -las02
cd ..
```
OR 
```
rm -rf build; mkdir -p build; cd build
cmake ..
make -j4
sudo make install
```
### Check that all libraries found

```
ldd bin/j2c
ldd bin/mxf
```
OR 
```
ldd j2c
ldd mxf
```
### Prepare test data

Please, prepare images: DTC-HDR-TIF-f-ML7_0000000.tif, DTC-HDR-TIF-f-ML7_0000178.tif, DTC-HDR-TIF-f-ML7_0000296.tif

```
mkdir -p data
cp ../DTC-HDR-TIF-f-ML7_0000000.tif data/
cp ../DTC-HDR-TIF-f-ML7_0000178.tif data/
cp ../DTC-HDR-TIF-f-ML7_0000296.tif data/
scripts/clone.sh data/DTC-HDR-TIF-f-ML7_0000000.tif data/input 0 10
scripts/clone.sh data/DTC-HDR-TIF-f-ML7_0000178.tif data/input 11 20
scripts/clone.sh data/DTC-HDR-TIF-f-ML7_0000296.tif data/input 21 30
scripts/clone.sh data/DTC-HDR-TIF-f-ML7_0000000.tif data/input 31 40
mkdir -p data/input_j2k
bin/j2c -i data/input -o data/input_j2k
mkdir -p data/output_j2k
bin/mxf -i data/input_j2k -o data/output_j2k/output.mxf
```
OR 
```
cd data
../scripts/test_process.sh < input_450.txt (or your stream description)
```
### Check the result with mediainfo tool

```
mediainfo data/output_j2k/output.mxf
```

### Results

TODO: format this or other way

Utility mediainfo for output.mxf should return description as here:

General
* Complete name                            : data/output_j2k/output.mxf
* Format                                   : MXF
* Format version                           : 1.3
* Format profile                           : OP-1a
* Format settings                          : Closed / Complete
* File size                                : 423 MiB
* Duration                                 : 1 s 710 ms
* Overall bit rate                         : 2 074 Mb/s
* Package name                             : Material Package / File Package: SMPTE ST 422 / ST 2067-5 frame wrapping of JPEG 2000 codestreams
* Encoded date                             : 2021-01-13 11:24:37.000
* Writing application                      : TJM converter 2.10.38
* Writing library                          : unix 2.10.38.27240.1

Video
* ID                                       : 2
* Format                                   : JPEG 2000
* Format profile                           : IMFMR4k@ML7SL0
* Codec ID                                 : 0D010301020C0600-0401020203010614
* Duration                                 : 1 s 710 ms
* Bit rate                                 : 2 074 Mb/s
* Width                                    : 3 840 pixels
* Height                                   : 2 160 pixels
* Display aspect ratio                     : 16:9
* Frame rate                               : 23.976 (24000/1001) FPS
* Color space                              : RGB
* Bit depth                                : 16 bits
* Scan type                                : Progressive
* Compression mode                         : Lossless
* Bits/(Pixel*Frame)                       : 10.427
* Stream size                              : 423 MiB
* Title                                    : Image Track
* Color range                              : Full
* Color primaries                          : BT.2020
* Transfer characteristics                 : PQ
* Matrix coefficients                      : BT.2020 non-constant
* Mastering display color primaries        : BT.2020
* Mastering display luminance              : min: 0.0050 cd/m2, max: 4000 cd/m2

Other #1
* ID                                       : 1-Material
* Type                                     : Time code
* Format                                   : MXF TC
* Frame rate                               : 23.976 FPS
* Time code of first frame                 : 00:00:00:00
* Time code settings                       : Material Package
* Time code, striped                       : Yes
* Title                                    : Timecode Track

Other #2
* ID                                       : 1-Source
* Type                                     : Time code
* Format                                   : MXF TC
* Frame rate                               : 23.976 FPS
* Time code of first frame                 : 00:00:00:00
* Time code settings                       : Source Package
* Time code, striped                       : Yes
* Title                                    : Timecode Track

