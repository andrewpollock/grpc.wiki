# Package build instructions for Debian unstable

## Prerequisites

`sudo apt-get install cowbuilder gitpkg git`

### Prepare cowbuilder

`sudo cowbuilder --create --basepath /var/cache/pbuilder/base-unstable.cow`

## Checkout source

`git clone https://github.com/andrewpollock/grpc.git`

`cd grpc`

`git config gitpkg.create-fake-orig 'true'`

`gitpkg debian/sid`

`cp ../deb-packages/grpc/grpc_0.6.0.orig.tar.gz ..`

## Build package

`sudo cowbuilder --build ../deb-packages/grpc/grpc_0.6.0-1.dsc`