Welcome to the KTX-Software-Binomial-Fork wiki.

See our [Release Notes on our main repo here](https://github.com/BinomialLLC/basis_universal/wiki/Release-Notes), which we're keeping in sync with this repo.

Also see the [Basis Universal Wiki](https://github.com/BinomialLLC/basis_universal/wiki). 

## Architecture Overview

The `btx` tool (and this repo) exists mainly for **validation, cross‑checking, interoperability testing, and standardization** of KTX2 files used with Basis Universal codecs.

```
codec:
  XUASTC LDR, UASTC HDR 6x6i, etc.

container:
  .ktx2 (DFD's, supercompression data, mip layout)
  or alternatively the .basis container

tooling:
  basisu CLI

run‑time:
  transcoder (basisu_transcoder.cpp)

two-way interoperability testing and validation :
  btx CLI
```
