
***

# Ubuntu 16.04 LTS Server, Ubuntu 16.10+, Debian 8 Jessie, Debian 9 Stretch

### Dependency Build Instructions 

```bash
sudo apt-get update && sudo apt-get upgrade   
sudo apt-get install git cmake make g++ curl wget
```   

### Cloning the Bananode's git repository
```bash
git clone --recursive https://github.com/BananoCoin/banano.git banano_build   
```

### Building static Boost
To automate this step, you can use `sudo banano_build/ci/bootstrap_boost.sh` which does essentially this:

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
cmake -DBOOST_ROOT=../[boost]/ -G "Unix Makefiles"   
make bananode   

```
To copy the binaries into the parent folder and see if they are working, you can use 
`cp bananode ../bananode && cd .. && ./bananode --diagnostics`

To start the node daemon in the background, use `nohup ./bananode --daemon &`, but beforehand you might want to edit the config.json in `Banano/config.json` to accept RPC calls and to change the default RPC port. 

# CentOS 7  (fails with c++: error: unrecognized command line option ‘-std=c++14’)

### Dependency Build Instructions 

```bash
sudo yum check-update   
sudo yum install git cmake gcc gcc-c++ libstdc++-static curl wget   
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
git clone --recursive https://github.com/BananoCoin/banano.git banano_build   
cd banano_build   
cmake -DBOOST_ROOT=../[boost]/ -G "Unix Makefiles"   
make bananode   
cp bananode ../bananode && cd .. && ./bananode --diagnostics
```

# Ubuntu 16.04 on Digital Ocean Droplet ($5/Month 1GB Ram, 1 Core, 25Gb SSD)
Sign up at digitalocean.com

Create Droplet

Add swap space -https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04

```bash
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

git clone https://github.com/BananoCoin/banano.git  
cd /banano

git submodule init  
git submodule update

cmake -DBOOST_ROOT=../[boost]/ -G "Unix Makefiles" 
 
make bananode

./bananode --daemon

# check block count  
./bananode --debug_block_count
```

# OSX

```
export CPLUS_INCLUDE_PATH=/usr/include/python2.7
git clone https://github.com/BananoCoin/banano.git
cd banano
sh ci/bootstrap_boost.sh
git submodule update --init --recursive
cmake -DBOOST_ROOT=../[boost]/ -G "Unix Makefiles"
make
./bananode --daemon
```

data will be stored in ~/Library/Banano