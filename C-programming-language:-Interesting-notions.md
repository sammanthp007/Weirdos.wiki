## On `config.h` and `HAVE_CONFIG_H`
*Info [found here](https://en.wikipedia.org/wiki/Prefix_header)*

- On *NIX systems, it is common to have a `config.h` header file generated at build time **that describes the capabilities of the system**. However, when using certain build systems *such as Visual Studio or Xcode*, this `config.h` may be unavailable. One technique to solve this is to have `HAVE_CONFIG_H` be a **pre-defined macro in the build-system that generates a config.h** so that code knows whether it needs to `#include config.h` (& is safe for use by build systems that do not have it).

Then one can run `HAVE_CONFIG_H` to generate the `config.h` if needed. This is normally done as so:
```
#ifdef HAVE_CONFIG_H
  #include "config.h"
#endif
```