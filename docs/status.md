# what works

status for the latest build, `17.0-20261231-2036` (linux 6.6). display, touch, wifi, camera and sound were checked on this build, calls on `17.0-20261231-1123`. other "yes" rows are from the november build.

| | |
|---|---|
| yes | works |
| partly | works with a catch, see notes |
| no | broken |
| ? | not tested yet, reports welcome |

## device

| feature | status | notes |
|---|---|---|
| display, touch, brightness | yes | 90 hz |
| navigation (3-button, gestures, back gesture) | yes | |
| wifi | yes | |
| hotspot | ? | |
| bluetooth | yes | |
| calls | yes | the screen stays on, see known issues |
| sms | ? | |
| mobile data, 5g | ? | |
| volte, vowifi | ? | |
| dual sim | ? | |
| camera | yes | |
| fingerprint | ? | |
| speaker, mic | yes | |
| earpiece, headphones | ? | |
| vibration | yes | fixed in the november build |
| gps | yes | |
| sensors (rotation, light) | yes | |
| proximity | no | off on purpose, see known issues |
| ir blaster | ? | |
| usb (file transfer, charging) | yes | |
| encryption | yes | |
| selinux | yes | enforcing |

benchmarks: [performance](performance.md).

## known issues

- the screen stays on during calls. sky has no real proximity sensor and the touchscreen one misfired, so it's off. use the power button to turn the screen off
- coming from the october (5.10) build needs a clean install
- the vibration can be missed once or twice in the first minute after boot

found something else? [report it](bug-reports.md).
