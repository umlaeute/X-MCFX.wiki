## getting the source code

~~~sh
git clone https://github.com/umlaeute/X-MCFX
~~~

Bugfixes go into the `develop` branch (which is the default).

## dependencies

- build infrastructure

      build-essential cmake pkg-config

- minimal JUCE dependencies

      libxrandr-dev libxinerama-dev libfreetype-dev libxcursor-dev libx11-dev

- additional JUCE dependencies

      fst-dev libasound-dev libjack-dev

- X-MCFX dependencies

      libfftw3-dev libsoxr-dev 

- optional X-MCFX dependencies (currently broken)

      libzita-convolver-dev


all in one line:

~~~sh
sudo apt install build-essential cmake pkg-config libfftw3-dev libsoxr-dev libx11-dev libxrandr-dev libxinerama-dev libfreetype-dev libxcursor-dev fst-dev libasound-dev libjack-dev
~~~

## building from the cmdline

~~~sh
mkdir build; cd build

cmake -DCMAKE_VERBOSE_MAKEFILE=ON -DJUCE_COPY_PLUGIN_AFTER_BUILD=OFF -DVSTSDK_PATH=/usr/include/pluginterfaces ..
make -j$(nproc)
~~~

For a more interactive configuration experience, you can also run `cmake-gui ..` (obviously, you'll need to have `cmake-gui` installed to do this).
I *highly recommend* to run this only *after* the initial `cmake` invokation (and before the `make` invocation),
in order to get some sane defaults...


## known bugs

- [x] [uses SSE includes but does not set SSE-flags](https://github.com/umlaeute/X-MCFX/issues/1)
- [x] [build fails on case-sensitive file-systems](https://github.com/umlaeute/X-MCFX/issues/3)
- [x] [FFTW3 linking fails with `thread`-related symbols](https://github.com/umlaeute/X-MCFX/issues/2)
- [x] [`NUM_CHANNELS` not defined](https://github.com/umlaeute/X-MCFX/issues/5)


see also https://github.com/umlaeute/X-MCFX/issues/