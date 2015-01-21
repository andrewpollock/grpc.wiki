# Getting your repo to a state where it can build

## Getting the submodules
`$ git submodule update --init`

## Install protobuf (manual for now)
    $ cd third_party/protobuf
    $ ./autogen.sh
    $ configure
    $ make
    $ sudo make install

## Install gtest and gflags
`$ apt-get install libgflags-dev libgtest-dev`

# Build and run tests
`$ ./tools/run_tests/run_tests.py -c dbg`
