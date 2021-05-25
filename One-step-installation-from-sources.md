Here is a script that should be able to install bgpview with this single script. It pulls dependencies and install the libraries under **`$BASEDIR`** defined at the top of the script. Tested on Comet node.

**Note**: this script does not work with new v6 code introduced by Shane (thus the `git checkout df301641f2663dcea437d1854e461c8a71aa9c42` line toward the end).

```bash
set -e

BASEDIR=/tmp/test-bgpview
SRCDIR=$BASEDIR/src
ENVDIR=$BASEDIR/env
LIBDIR=$ENVDIR/lib
HDRDIR=$ENVDIR/include

mkdir -p $BASEDIR $ENVDIR $LIBDIR $HDRDIR $SRCDIR

cd $SRCDIR
curl -O https://research.wand.net.nz/software/wandio/wandio-4.2.1.tar.gz
tar zxf wandio-4.2.1.tar.gz
cd wandio-4.2.1
CPPFLAGS="-I$HDRDIR" LDFLAGS="-L$LIBDIR" ./configure --prefix=$ENVDIR/
make
make install

cd $SRCDIR
git clone https://github.com/edenhill/librdkafka.git
cd librdkafka
git checkout v0.11.6
CPPFLAGS="-I$HDRDIR" LDFLAGS="-L$LIBDIR" ./configure --prefix=$ENVDIR/
make
make install

cd $SRCDIR
wget https://www.caida.org/catalog/software/dbats/downloads/dbats-0.1.tar.gz
tar xvzf dbats-0.1.tar.gz
cd dbats-0.1
CPPFLAGS="-I$HDRDIR" LDFLAGS="-L$LIBDIR" ./configure --prefix=$ENVDIR/
make
make install

cd $SRCDIR
wget https://github.com/yaml/libyaml/releases/download/0.2.5/yaml-0.2.5.tar.gz
tar xvzf yaml-0.2.5.tar.gz
cd yaml-0.2.5
CPPFLAGS="-I$HDRDIR" LDFLAGS="-L$LIBDIR" ./configure --prefix=$ENVDIR/
make
make install

cd $SRCDIR
wget https://github.com/CAIDA/libtimeseries/releases/download/v1.0.0/libtimeseries-1.0.0.tar.gz
tar xvzf libtimeseries-1.0.0.tar.gz
cd libtimeseries-1.0.0
CPPFLAGS="-I$HDRDIR" LDFLAGS="-L$LIBDIR" ./configure --prefix=$ENVDIR/
make
make install

cd $SRCDIR
wget https://github.com/CAIDA/libipmeta/releases/download/v3.1.0/libipmeta-3.1.0.tar.gz
tar xvzf libipmeta-3.1.0.tar.gz
cd libipmeta-3.1.0
CPPFLAGS="-I$HDRDIR" LDFLAGS="-L$LIBDIR" ./configure --prefix=$ENVDIR/
make
make install

cd $SRCDIR
wget https://github.com/CAIDA/libbgpstream/releases/download/v2.0.0/libbgpstream-2.0.0.tar.gz
tar xvzf libbgpstream-2.0.0.tar.gz
cd libbgpstream-2.0.0
# disable wandio check
sed '14210,14216{s/^/# /}' -i configure
CPPFLAGS="-I$HDRDIR" LDFLAGS="-L$LIBDIR" ./configure --without-kafka --prefix=$ENVDIR/
make
make install

cd $SRCDIR
git clone https://github.com/CAIDA/bgpview.git
cd bgpview
git checkout df301641f2663dcea437d1854e461c8a71aa9c42
./autogen.sh
CPPFLAGS="-I$HDRDIR" LDFLAGS="-L$LIBDIR" ./configure --prefix=$ENVDIR/
make
make install
```