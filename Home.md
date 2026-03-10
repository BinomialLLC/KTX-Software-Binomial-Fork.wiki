Welcome to the KTX-Software-Binomial-Fork wiki.

See our [Release Notes on our main repo here](https://github.com/BinomialLLC/basis_universal/wiki/Release-Notes), which we're keeping in sync with this repo.

Also see the [Basis Universal Wiki](https://github.com/BinomialLLC/basis_universal/wiki). 

## Architecture Overview

The `btx` tool (and this repo) exists mainly for **cross‑checking and early interoperability testing** of KTX2 files used with Basis Universal related codecs. Specifically, `btx` can be used to test if KTX2 files emitted by `basisu` are readable, and vice versa. It cannot be used for KTX2 specification validation purposes (this command was completely disabled). That's specifically `ktx`'s job, which is [upstream of this fork](https://github.com/khronosGroup/KTX-Software/).

```
codecs:
  XUASTC LDR, UASTC HDR 6x6i, etc.

container:
  .ktx2 (DFD's, supercompression data, mip layout)
  or alternatively the .basis container

tooling:
  basisu CLI

run‑time:
  transcoder (basisu_transcoder.cpp)

two-way interoperability testing, basisu codec integration testing:
  btx CLI

KTX2 specification validity testing:
  ktx CLI
```
