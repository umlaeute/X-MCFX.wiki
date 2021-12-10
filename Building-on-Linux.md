## dependencies

- VST2
- ...

## cmdline

~~~sh
cmake -DCMAKE_VERBOSE_MAKEFILE=ON -DCMAKE_VERBOSE_MAKEFILE=ON -DVSTSDK_PATH=/usr/include/pluginterfaces ..
make
~~~



## known bugs

- [x] [uses SSE includes but does not set SSE-flags](https://github.com/umlaeute/X-MCFX/issues/1)
- [x] [build fails on case-sensitive file-systems](https://github.com/umlaeute/X-MCFX/issues/3)
- [x] [FFTW3 linking fails with `thread`-related symbols](https://github.com/umlaeute/X-MCFX/issues/2)
- [ ] [`NUM_CHANNELS` not defined](https://github.com/umlaeute/X-MCFX/issues/5)
