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

## Build package

`sudo cowbuilder --basepath /var/cache/pbuilder/base-unstable.cow --build ../deb-packages/grpc/grpc_0.6.0-1.dsc`

### Check package

`lintian /var/cache/pbuilder/result/grpc_0.6.0-1_amd64.changes`

### Sign package

`debsign /var/cache/pbuilder/result/grpc_0.6.0-1_amd64.changes`

### Upload package to Debian

`debrelease /var/cache/pbuilder/result/grpc_0.6.0-1_amd64.changes`