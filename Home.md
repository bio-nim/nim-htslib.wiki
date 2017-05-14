Welcome to the nim-htslib wiki!

# Getting started

1. Install **htslib** (or use our version from **pbbam**, provided as a "submodule").
1. Install Nim.
1. Build and test **nim-htslib**.

See [[Requirements]] for more details.

## Run example
Assuming you have **nim** but not **htslib**:

    make submodule
    make build-htslib
    make test
    make

To try your own input:

	MY_FASTA=foo.fasta make