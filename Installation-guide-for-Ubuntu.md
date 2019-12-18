```
# setup CAIDA software repo and install dependencies
curl -S https://pkg.caida.org/os/ubuntu/bootstrap.sh | bash
sudo apt install bgpstream libtimeseries libwandio1-dev

git clone git@github.com:CAIDA/libipmeta.git
cd libipmeta
git checkout v1.0.0
git submodule init
git submodule update
./build_latest.sh
sudo make install
sudo ldconfig
cd ..

git clone git@github.com:CAIDA/bgpview.git
cd bgpview
./autogen.sh
./configure
make
sudo make install
sudo ldconfig
cd ..
```