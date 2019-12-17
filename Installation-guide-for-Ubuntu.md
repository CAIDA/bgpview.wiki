```
curl -S https://pkg.caida.org/os/ubuntu/bootstrap.sh | bash
sudo apt install bgpstream

git clone git@github.com:CAIDA/libipmeta.git
cd libipmeta
git checkout v1.0.0
./autogen.sh
./configure
make
sudo make install
cd ..

git clone git@github.com:CAIDA/bgpview.git
cd bgpview
./autogen.sh
./configure
make
sudo make install
sudo ldconfig
```