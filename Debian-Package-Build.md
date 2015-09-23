# Package build instructions for Debian

First (very important), figure out which distribution you're targeting:
* [unstable](#for-debian-unstable)
* [stable](#for-debian-stable-backports)

# For Debian unstable

## Prerequisites
~~~
sudo apt-get install cowbuilder gitpkg git dupload

git config gitpkg.create-fake-orig 'true'
~~~
### Prepare cowbuilder

`sudo cowbuilder --create --basepath /var/cache/pbuilder/base-unstable.cow`

## Checkout source
~~~
git clone https://github.com/grpc/grpc.git

cd grpc

gitpkg debian/sid
~~~

## Build package
~~~
git checkout debian/sid

version=$(dpkg-parsechangelog -S Version)

sudo DEB_BUILD_OPTIONS=nocheck cowbuilder --build \
../deb-packages/grpc/grpc_${version}.dsc \
--basepath /var/cache/pbuilder/base-unstable.cow
~~~

### Check package

`lintian /var/cache/pbuilder/result/grpc_${version}_amd64.changes`

### Sign package

`debsign /var/cache/pbuilder/result/grpc_${version}_amd64.changes`

### Upload package to Debian
~~~
FTP_PASSIVE=1 dupload --to anonymous-ftp-master \
/var/cache/pbuilder/result/grpc_${version}_amd64.changes
~~~

# For Debian stable-backports

## Prerequisites
~~~
sudo apt-get install cowbuilder gitpkg git dupload

git config gitpkg.create-fake-orig 'true'
~~~
### Prepare cowbuilder

~~~
sudo cowbuilder --create --distribution jessie \
--basepath /var/cache/pbuilder/base-stable.cow
~~~

## Checkout source
~~~
git clone https://github.com/grpc/grpc.git

cd grpc

gitpkg debian/backports
~~~

## Build package
~~~
git checkout debian/backports

version=$(dpkg-parsechangelog -S Version)

sudo DEB_BUILD_OPTIONS=nocheck cowbuilder --build \
../deb-packages/grpc/grpc_${version}.dsc \
--basepath /var/cache/pbuilder/base-stable.cow
~~~

### Check package

`lintian /var/cache/pbuilder/result/grpc_${version}_amd64.changes`

### Sign package

`debsign /var/cache/pbuilder/result/grpc_${version}_amd64.changes`

### Upload package to Debian
~~~
FTP_PASSIVE=1 dupload --to anonymous-ftp-master \
/var/cache/pbuilder/result/grpc_${version}_amd64.changes
~~~
