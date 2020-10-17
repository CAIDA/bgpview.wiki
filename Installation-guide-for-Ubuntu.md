```
# setup CAIDA software repo and install dependencies
curl -S https://pkg.caida.org/os/ubuntu/bootstrap.sh | bash
sudo apt install bgpstream libtimeseries libwandio1-dev

wget https://github.com/CAIDA/libipmeta/releases/download/v1.0.0/libipmeta-1.0.0.tar.gz
tar zxf libipmeta-1.0.0.tar.gz
cd libipmeta-1.0.0/
./configure
sudo make install
sudo ldconfig
cd ..

#git clone git@github.com:CAIDA/bgpview.git
git clone https://github.com/CAIDA/bgpview.git
cd bgpview
./autogen.sh
./configure
make
sudo make install
sudo ldconfig
cd ..
```