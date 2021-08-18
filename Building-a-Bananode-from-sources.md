# Ubuntu 16.04, 18.04, and 20.04, Debian 8, 9, 10, and 11 

### Recommended Hardware

* Run the node in a datacenter. Most SSD VPS packages will work. (DigitalOcean, Vultr, Hetzner, OVH, etc.)
* 1 modern CPU core minimum. 2 or more is recommended especially for voting nodes and principal nodes.
* 10GB Free disk space (Blockchain database is ~5.2GB in size at the moment)
* 2 GB system RAM or more. 4 GB or more is recommended especially for voting nodes and principal nodes

### Installing dependencies 

```bash
sudo apt-get update && sudo apt-get upgrade   
sudo apt-get install -y git cmake make g++ curl wget python-dev
apt install python3-pip
pip install cmake-format
```   

### Installing precompiled Boost (Ubuntu 20.04, Debian 10, Debian 11)

If your distribution includes boost 1.67 or newer (e.g. Ubuntu 20.04) you can skip the next section and simply run:

```
sudo apt install -y libboost-all-dev
```

### Building static Boost (Ubuntu 16.04, Ubuntu 18.04, Debian 8, Debian 9)

To automate this step, you can use `sudo banano_build/util/build_prep/bootstrap_boost.sh  --m` (the optional m 'minimum' flag reduces compilation time but may break Boost for other use cases than building the bananode) which does essentially this:

```bash
wget https://netix.dl.sourceforge.net/project/boost/boost/1.69.0/boost_1_69_0.tar.gz   
tar xzvf boost_1_69_0.tar.gz   
cd boost_1_69_0   
./bootstrap.sh --with-libraries=filesystem,iostreams,log,program_options,thread   
./b2 --prefix=/usr/local/boost link=static install   
cd ..
```

### Cloning the Bananode's git repository
```bash
## check out master branch
git clone --recursive https://github.com/BananoCoin/banano.git banano_build   
```
NOTE: the above checks out the master branch. To check out the V22development branch see below.

```bash
## check out V22development branch
git clone --branch V22development --recursive https://github.com/BananoCoin/banano.git banano_build
```

### Building bananode

```bash
cd banano_build   

git submodule update --init --force --recursive

cmake -DBOOST_ROOT=/usr/local/boost/ -G "Unix Makefiles"   
make bananode   

```
Optional: You can also add custom cmake flags like ` -DACTIVE_NETWORK=nano_test_network ` if you want to run a private testnet. 

for the experimental nanocurrency-V22.1 branch

instructions based on nanocurrency's instructions: https://docs.nano.org/integration-guides/build-options/#node_1

```
git clone --branch nanocurrency-V22.1 --recursive https://github.com/BananoCoin/banano.git banano_build
cd banano_build
export BOOST_ROOT=`pwd`/../boost_build
bash util/build_prep/bootstrap_boost.sh -m
cmake -G "Unix Makefiles" .
make bananode
cp bananode ../bananode && cd .. && ./bananode --diagnostics
```


To copy the binaries into the parent folder and see if they are working, you can use 
`cp bananode ../bananode && cd .. && ./bananode --diagnostics`
This will also create the `/root/BananoData` folder that will contain all specific data. If you want to use a different folder, you can add a custom `--data_path /root/BananoData` parameter each time you run bananode. 

To start the node daemon in the background, use `nohup ./bananode --daemon &`, but beforehand you might want to edit the config.json in `BananoData/config.json` to `"rpc_enable": "true",` in order to accept RPC calls. You can also change the default RPC port, and enable critical commands with `"enable_control": "true",` if you want to use the node's wallets. If you do this, make sure that you specify the host that is allowed to access the RPC interface in the `"address"` field. Use IPv6 notation for this (e.g. `::1` for localhost, or `::ffff:115.35.63.22` for a remote host), to avoid problems.

RPC commands are explained in [NANO's wiki](https://github.com/nanocurrency/nano-node/wiki/RPC-protocol). Only use the 'raw' unit when sending commands to the Bananode. Detailed implementation guides will be released shortly.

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

# compiling on low end VPS

You'll need either 2GB Ram for a successful compile, or a generous swap file: 

sudo fallocate -l 2G /swapfile  
sudo chmod 600 /swapfile  
sudo mkswap /swapfile  
sudo swapon /swapfile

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

To shorten boost build time, you can add `--m` after bootstrap_boost.sh, but you may break boost for other use cases then. 

data will be stored in ~/Library/Banano

# Creating the wallet for your representative

1. If you plan to use your node as a representative in Banano network voting consensus, you must create a wallet within your node so that you can share it with your friends / family / community so that they can delegate their voting weight to your node and thus contribute with network decentralization. In order to this, you need to follow the next steps:
2. If `./bananode --debug_block_count` command output is fine you will receive the current block state and it will be ready to go;
3. Do a RPC call with `curl -d '{ "action" : "wallet_create" }' [::1]:7071` to generate your wallet's seed. Take on consideration about ipv6 usage. If your node is running over ipv4 use `curl -d '{ "action" : "wallet_create" }' 127.0.0.1:7071` instead. `7071` is Banano node port and you need to keep it free for sharing information with another pairs;
4. After done, you must have your seed and it will look like this `82E20E9E4FC8957A223E05E8325FD39BB6EA81A2D8DB40B3E79227BB6557BC1`, make sure you copy it in a safe place (use a pen or an offline environment for this). Generate a new account for your seed sending this RPC command `curl -d '{ "action": "account_create", "wallet": "82E20E9E4FC8957A223E05E8325FD39BB6EA81A2D8DB40B3E79227BB6557BC1" }' 127.0.0.1:7071` and voilá! The output will be a ban_address that you will use to set your representative in all your seeds, friend or family ones.