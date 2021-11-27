Welcome to the imstall wiki!

Here's CMake 3.20:

```sh
sudo apt-get install -y gcc gdb
sudo apt-get install -y build-essential
sudo apt-get install -y tree curl git htop libssl-dev
pushd /tmp
curl -L 'https://github.com/Kitware/CMake/releases/download/v3.20.0/cmake-3.20.0.tar.gz' | tar -zxv
cd cmake-3.20.0/
./bootstrap
make
sudo make install

cmake --version
```
