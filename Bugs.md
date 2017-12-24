- [keynote(5) crash](https://marc.info/?l=openbsd-bugs&m=151241602413133&w=2)
- [multiple make(1) crashes](https://marc.info/?l=openbsd-bugs&m=151241726613504&w=2)
- [hostapd(8) crash](https://marc.info/?l=openbsd-bugs&m=151241680213384&w=2)

```
~/source/oss-metrics/OpenBSD/data/for_sergey$ doas pkg_add chessx
quirks-2.367 signed on 2017-10-03T11:21:28Z
chessx-1.4.6p0:quazip-qt5-0.7.3p3: ok
chessx-1.4.6p0:qtsvg-5.9.1p0: ok
chessx-1.4.6p0: ok
~/source/oss-metrics/OpenBSD/data/for_sergey$ chessx 
QStandardPaths: XDG_RUNTIME_DIR not set, defaulting to '/tmp/runtime-sergeyb'
libpng warning: iCCP: known incorrect sRGB profile
PulseAudioService: pa_context_connect() failed
PulseAudioService: pa_context_connect() failed
Assertion 'pthread_mutex_unlock(&m->mutex) == 0' failed at pulsecore/mutex-posix.c:108, function void pa_mutex_unlock(pa_mutex *)(). Aborting.
Abort trap (core dumped) 

```