
***

# Ubuntu 16.04 LTS Server, Ubuntu 16.10+, Debian 8 Jessie, Debian 9 Stretch

### Dependency Build Instructions 

```bash
sudo apt-get update && sudo apt-get upgrade   
sudo apt-get install -y git cmake make g++ curl wget python-dev
```   

### Cloning the Bananode's git repository
```bash
git clone --recursive https://github.com/BananoCoin/banano.git banano_build   
```

### Building static Boost
```bash
wget -O boost_1_66_0.tar.gz https://netix.dl.sourceforge.net/project/boost/boost/1.66.0/boost_1_66_0.tar.gz   
tar xzvf boost_1_66_0.tar.gz   
cd boost_1_66_0   
./bootstrap.sh --with-libraries=filesystem,iostreams,log,program_options,thread   
./b2 --prefix=../[boost] link=static install   
cd ..
```

### Building bananode

```bash
cd banano_build   

git submodule update --init --force --recursive

cmake -DBOOST_ROOT=../[boost]/ -G "Unix Makefiles"   
make bananode   

```
You can also add custom cmake flags like ` -DACTIVE_NETWORK=banano_test_network `

To copy the binaries into the parent folder and see if they are working, you can use 
`cp bananode ../bananode && cd .. && ./bananode --diagnostics`

To start the node daemon in the background, use `nohup ./bananode --daemon &`, but beforehand you might want to edit the config.json in `Banano/config.json` to accept RPC calls and to change the default RPC port. 


If a build fails, delete these temporary files before you try again
```
rm -rf CmakeCache.txt
rm -rf CMakeFiles
```

# CentOS 7  

You need to install a custom repository or this will fail with c++: error: unrecognized command line option ‘-std=c++14’

```bash
sudo yum -y check-update   
sudo yum -y install git curl wget bzip2 python-devel cmake

sudo yum -y install centos-release-scl
sudo yum -y install devtoolset-7
scl enable devtoolset-7 bash

sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo yum install -y cryptopp cryptopp-devel
```

Tools that are included in the above package: gcc gcc-c++  libstdc++-static make

# Digital Ocean Droplet ($5/Month 1GB Ram, 1 Core, 25Gb SSD)

You'll need at least 2GB Ram for a successful compile this, or a generous swap file. 

sudo fallocate -l 2G /swapfile  
sudo chmod 600 /swapfile  
sudo mkswap /swapfile  
sudo swapon /swapfile

sudo apt-get update  
sudo apt-get install g++ make cmake -y

wget -O boost_1_66_0.tar.gz https://dl.bintray.com/boostorg/release/1.66.0/source/boost_1_66_0.tar.gz  
tar xzvf boost_1_66_0.tar.gz  
cd boost_1_66_0  
./bootstrap.sh  
./b2 --prefix=../[boost] link=static install  
cd ..

git clone --recursive https://github.com/BananoCoin/banano.git banano_build   
cd banano_build/

git submodule update --init --force --recursive

cmake -DBOOST_ROOT=../[boost]/ -G "Unix Makefiles" 
 
make bananode

./bananode --daemon

# check block count  
./bananode --debug_block_count


# OSX

```export CPLUS_INCLUDE_PATH=/usr/include/python2.7
git clone https://github.com/BananoCoin/banano.git
cd banano
sh ci/bootstrap_boost.sh
git submodule update --init --recursive
cmake -DBOOST_ROOT=/usr/local/boost/ -G "Unix Makefiles"
make
./bananode --daemon
```

data will be stored in ~/Library/Banano