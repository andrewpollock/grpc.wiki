# Package build instructions for Debian unstable

## Prerequisites

`sudo apt-get install cowbuilder gitpkg git`
`git config gitpkg.create-fake-orig 'true'`

### Prepare cowbuilder

`sudo cowbuilder --create --basepath /var/cache/pbuilder/base-unstable.cow`

## Checkout source

`git clone https://github.com/andrewpollock/grpc.git`

`cd grpc`

`gitpkg debian/sid`

`cp ../deb-packages/grpc/grpc_0.6.0.orig.tar.gz ..`

## Build package

`sudo cowbuilder --build ../deb-packages/grpc/grpc_0.6.0-1.dsc`