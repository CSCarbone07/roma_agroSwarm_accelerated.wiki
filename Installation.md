Welcome to the AgroSwarm wiki!

# Introduction

In this guide we explain how to install our system, for this you need to download the repo and compile the code.

* **Regular Installation**: It runs faster but you need to make sure your libraries are compatible with the simulator.
* **Dockers Installation**: You do not have to worry about compatibility issues but it runs slower.

There are two ways to achieve this:

## Regular Installation

First start by downloading our project in your preferred folder with the command:

```
git clone git@github.com:CSCarbone07/roma_agroSwarm_accelerated.git
```

Then, on the simlator's folder, go to the release folder and create the build folder:

```
cd release
```
```
mkdir build
```
```
cd build
```

To compile the project run in the build folder:

```
cmake -DFT_WITH_ZLIB=ON -DCMAKE_DISABLE_FIND_PACKAGE_HarfBuzz=TRUE ..
```
```
make -j4
```

When you make changes to the code you only need to run the last command to recompile the project.

## Dockers Installation

If you are having troubles with dependencies you may use our *Dockerfile* to use our simulator. 

### Getting dockers

Dockers is a container system which allows you to run programs with isolated libraries and drivers so you do not have to worry about incompatibilities with the library versions used for your other projects. If you have never used dockers before, it would be healthy to take a look to the [basic terminology](https://docs.microsoft.com/en-us/dotnet/architecture/microservices/container-docker-introduction/docker-terminology) so you can understand better what is going on during the steps presented in this guide.

To install our system with dockers you first need to have it properly installed in your Ubuntu system, for this you can follow their website guidelines:

[Dockers installation guide](https://docs.docker.com/desktop/linux/install/ubuntu/)

Dockers installation guide has gave us troubles sometimes in the past, if you get any problems you may try this alternate guide:

[Dockers installation guide by DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

Once you have dockers installed you might want to run the following commands so you can run dockers [without the sudo command](https://docs.docker.com/engine/install/linux-postinstall/). For this use the following commands

```
sudo groupadd docker
```
```
sudo usermod -aG docker $USER
```
At this point you should logout and login, but you may use the following command in the meantime if you are not able to logout:
```
newgrp docker
```
Note that this last command only works in the terminal where you run it.

### To build and compile

To build the image go to the project main folder and build the docker image with the command:

```
docker image build -t roma_agro_swarm_accelerated .
```
```
run -it -v $HOME/<yourPathTo"roma_agroSwarm_accelerated">:/home/cscarbone roma_agro_swarm_accelerated
```

Now you can compile the project

```
cd release
```
```
mkdir build
```
```
cd build
```

To compile the project run in the build folder:

```
cmake -DFT_WITH_ZLIB=ON -DCMAKE_DISABLE_FIND_PACKAGE_HarfBuzz=TRUE ..
```
```
make -j4
```



## Running the simulation

To run a single run of the simulator you need to use the command (in the build folder)

```
./MACPP -i ../test.yaml
```

If you want a serial of simulations in a row you can use one of our automated simulation codes (while in the project root folder):

```
cd release/runs/IG/cscarbone/base_10_50runs 
```
```
./IGruns_greedy_0_0.sh
```


