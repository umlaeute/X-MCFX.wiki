## getting the source code

~~~sh
git clone git@github.com:umlaeute/X-MCFX
~~~

Bugfixes go into the `develop` branch (which is the default).

## dependencies

- VST2 or some alternative

      apt install fst-dev

- ...

## building from the cmdline

~~~sh
mkdir build
cd build

cmake -DCMAKE_VERBOSE_MAKEFILE=ON -DVSTSDK_PATH=/usr/include/pluginterfaces ..
make -j8
~~~

for a more interactive configuration experience, you can also run `cmake-gui ..`.
I *highly recommend* to run this only *after* the initial `cmake` invokation (and before the `make` invocation),
in order to get some sane defaults...


## known bugs

- [x] [uses SSE includes but does not set SSE-flags](https://github.com/umlaeute/X-MCFX/issues/1)
- [x] [build fails on case-sensitive file-systems](https://github.com/umlaeute/X-MCFX/issues/3)
- [x] [FFTW3 linking fails with `thread`-related symbols](https://github.com/umlaeute/X-MCFX/issues/2)
- [x] [`NUM_CHANNELS` not defined](https://github.com/umlaeute/X-MCFX/issues/5)


see also https://github.com/umlaeute/X-MCFX/issues/