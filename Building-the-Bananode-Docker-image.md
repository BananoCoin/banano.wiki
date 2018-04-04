Docker is an effective and easy method of running a bananode. To do this, you need to install docker, obtain an image or build one yourself, and finally run the containers.

To build the docker image you will also need to install [git](https://git-scm.com/).

***

## 1) [Install Docker](https://www.docker.com/community-edition) 

The docker-ce distribution is recommended. Test with ```docker run hello-world```.

## 2) Obtain Image

When in possession of a working docker installation, you have two options when it comes to running a node:

a) Pull the built image from the dockerhub registry - ```docker pull banano/bananode:latest```. TODO

or 

b) Building the docker from source. 

The following commands should build a banano docker image from source:

```
git clone https://github.com/BananoCoin/banano
cd banano
git submodule update --init --recursive
cd docker
node/build.sh live   # choose a network - live, beta or test
```

## 3) Run the image

Banano uses distinct ports from Nano, and RPC is enabled by default.

```docker run -d -p 7071:7071/udp -p 7071:7071 -p 7072:7072 -v ~:/root banano-node:latest```

Test the node is up with:
 
```curl -d '{"action": "block_count"}' localhost:7072```

And check if peer count has went up on [official monitor](https://node.banano.co.in)