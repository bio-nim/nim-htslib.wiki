## Nim
* https://nim-lang.org/install.html

## htslib
We provide an older htslib via the pbbam submodule.
It is easy to build htslib locally.

	make build-htslib

I do not know how to install htslib given our cmakefiles,
but that is not necessary.

But in theory, we can build our Nim code
against an already installed version
of htslib. We only need to pass the right `-I/-L` flags to cc
via Nim somehow.

In theory, we can build our Nim code against a more recent
version of htslib, since the older parts are usually not
modified. We do not yet support compile-time modifications
like `BAM_NO_ID`, so there could be some minor problems to work out.

## Components
(These were required to create the Nim files, but in theory in
headers could be used to *build* **nim-htslib**.)

**pbbam** uses the following htslib headers:
```c
#include <htslib/bgzf.h>
#include <htslib/faidx.h>
#include <htslib/hfile.h>
#include <htslib/hts.h>
#include <htslib/kstring.h>
#include <htslib/sam.h>
#include <htslib/vcf.h>
```
We have run **c2nim** on those, but our wrappers still need some work.
Note that some CPP macros have become templates, and some
static-inline functions have been translated into Nim procedures.