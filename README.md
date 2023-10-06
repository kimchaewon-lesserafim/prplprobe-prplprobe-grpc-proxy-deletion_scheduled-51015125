# tr181_grpc_proxy

[TOC]

## Introduction

This is the Eyes'ON TR-181 gRPC proxy which forward data model changes to other processes through gRPC and reflect gRPC configuration changes on the data model.

## Sequence Diagrams

### Objects and Parameters

To bind gRPC configuration on data model, we need to provide:
- Object: Data model path on which we want to copy the get function's result
- Get function: gRPC function to be called to get the corresponding configuration and copy it on the data model
- Set function: gRPC function to be called when the data model is modified

```mermaid
sequenceDiagram
    participant Bus
    participant proxy
    participant gRPC server

    proxy ->> Bus: create "Object"
    par Refresh DM
        loop Every <interval> seconds
            proxy ->> gRPC server: call "Get function"
            gRPC server ->> proxy: reply protobuf
            opt message changed
                proxy ->> proxy: convert protobuf message using reflection
                proxy ->> Bus: create subobjects, instances and parameters
                proxy ->> proxy: store message
            end
        end
    and DM change handler
        Bus -->> proxy: DM change event
        proxy ->> proxy: convert DM object using reflection
        proxy ->> proxy: populate protobuf message
        proxy ->> gRPC server: call "Set function"
    end
```

### RPCs

To bind gRPC's RPCs with data model's RPCs, we need to provide:
- Object: Data model path on which we want to add the RPC
- RPC function: gRPC function to be called when using the data model's RPC
- Custom binding: function to be called instead of the generic one if we want to manage an RPC differently

In the follwoing diagram, we suppose there isn't any custom binding.

```mermaid
sequenceDiagram
    participant Bus
    participant proxy
    participant gRPC server

    proxy ->> Bus: create "RPC function" on "Object" with an args parameter
    par RPC called on the DM
        Bus -->> proxy: forward arguments
        proxy ->> proxy: convert arguments to protobuf
        proxy ->> gRPC server: call "RPC function"
        gRPC server ->> proxy: return reply
        proxy ->> proxy: convert reply to string
        proxy ->> Bus: return reply
    end
```

## Building, installing, running and testing

### Docker container

You could install all tools needed for testing and developing on your local machine, but it is easier to just use a pre-configured environment. Such an environment is already prepared for you as a docker container.

### Install Docker Engine

Before a container can be used, a container engine is needed. The most common available container engine is `Docker`.

How to install the `Docker Engine` depends on the Linux distribution you are using. 

- [Get Docker Engine - Community for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu)
- [Get Docker Engine - Community for Debian](https://docs.docker.com/install/linux/docker-ce/debian/)
- [Get Docker Engine - Community for Fedora](https://docs.docker.com/install/linux/docker-ce/fedora/)
- [Get Docker Engine - Community for CentOS](https://docs.docker.com/install/linux/docker-ce/centos/)

If your distribution is not mentioned in the list above, you can look at this alternative:

- [Install from binaries](https://docs.docker.com/engine/install/binaries/)

Or search on the internet on how to install the docker engine for your distribution.

Please read [Post-installation steps for Linux](https://docs.docker.com/engine/install/linux-postinstall/) after you installed the docker engine.


### Fetch Container Image

Once the docker engine is installed you can fetch the `eyeson-prpl` container image. The image can be fetched using the docker command: [docker pull](https://docs.docker.com/engine/reference/commandline/pull/).

Fetch the image:

```shell
docker pull nexusinternal.rd.softathome.com:5000/figaro/eyeson-prpl:master
```

Once you pulled the image, you are ready to set-up your workspace and create your container.

### Building

#### Building tr181_grpc_proxy

For this tutorial we assume that the workspace directory is called `~/workspace/`

1. Clone the git repository

    To be able to build it, you need the source code. So open the desired target directory and clone the application.

    ```bash
    cd ~/workspace
    git clone git@gitlab.com:soft.at.home/sah_figaro/eyeson/tr181_grpc_proxy.git
    ``` 

2. Launch Container

    To simplify docker run command, we use the script run_docker.sh.
    You can get it here: https://gitlab.com/soft.at.home/sah0352/my_tools/-/blob/main/run_docker.sh

    Start the docker:
    ```bash
    cd /home/$USER/workspace/tr181_grpc_proxy
    ./run_docker.sh nexusinternal.rd.softathome.com:5000/figaro/eyeson-prpl:master
    ```

    The name of the created container is a random sha1 hash. You can get it using `docker ps` command.

    To test that the container is working correctly execute the following command:

    ```bash
    docker exec -ti <sha1> /bin/bash
    ```

    This should open a terminal in your running container. The shared workspace directory should be available.

    From now, all commands provided should be executed in the container and not on your host system, unless otherwise specified.

3. Build it

    ```bash
    cd /home/$USER/workspace/tr181_grpc_proxy
    make
    ```

### Installing

#### Using make target install

You can use the install target in the makefile to install the plugin

```bash
cd /home/$USER/workspace/tr181_grpc_proxy
make install
```

#### Using package

From within the container you can create packages.

```bash
cd /home/$USER/workspace/tr181_grpc_proxy
make package
```

The packages generated are:

```
/home/$USER/workspace/tr181_grpc_proxy/tr181_grpc_proxy-<VERSION>.tar.gz
/home/$USER/workspace/tr181_grpc_proxy/tr181_grpc_proxy-<VERSION>.deb
```

You can copy these packages and extract/install them.

For ubuntu or debian distributions use dpkg:

```bash
sudo dpkg -i /home/$USER/workspace/tr181_grpc_proxy/tr181_grpc_proxy-<VERSION>.deb
```

### Running

#### Running tr181_grpc_proxy

To run tr181_grpc_proxy you can use the init.d script:
```bash
/etc/init.d/tr181_grpc_proxy start
```

If you want to run it without the script, you can run the binary directly:
```bash
cd /usr/lib/eyeson/modules/tr181_grpc_proxy
./tr181_grpc_proxy
```

### Testing

#### Run tests

1. Install dependencies

    No extra dependencies are needed for testing the `tr181_grpc_proxy`.

2. Run tests

    You can run the tests by executing the following command.
    
    ```bash
    cd /home/$USER/workspace/tr181_grpc_proxy
    make test
    ```
    
    This last will run the unit-tests and generate the test coverage reports in one go.

#### Coverage reports

The coverage target will generate coverage reports using [gcov](https://gcc.gnu.org/onlinedocs/gcc/Gcov.html) and [gcovr](https://gcovr.com/en/stable/guide.html).

A summary for each file (*.cc file) is printed in your console after the tests are run.
A HTML version of the coverage reports is also generated. These reports are available in the output directory of the compiler used.
Example: using native gcc
The HTML coverage reports can be found at `/home/$USER/workspace/tr181_grpc_proxy/output/coverage/report`

You can easily access the reports in your browser.
On the host:
```bash
cd /home/$USER/workspace/tr181_grpc_proxy
firefox output/coverage/report/tr181_grpc_proxy_coverage.html
```

#### Tests reports

Test reports can be found in `/home/$USER/workspace/tr181_grpc_proxy/output/test/report`.
The most interesting part is in `Temporary` folder:
- `LastTest.log` file which contains traces of the test execution.
- `MemoryChecker.<i>.log` files contains the valgrind logs for each test in the order it was run (cf `LastTest.log`).

