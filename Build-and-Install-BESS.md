# Welcome!

This page provides the step-by-step guide to install and get started with BESS! If you have any questions, feel free to [file an issue to get help from the BESS development team](https://github.com/omec-project/bess/issues). We recommend you read the [BESS Overview](https://github.com/omec-project/bess/wiki/BESS-Overview) first to get a lay of the land before getting started.

# Build BESS in a VM

If you want to run BESS in a bare-metal machine, please skip this section. Alternatively, if you're just looking to play around with BESS and get started, many developers run BESS inside of a virtual machine. A known-good configuration is running in VirtualBox with a fresh Ubuntu 16.04 install. Make sure your VM has at least two vcpus and 5GB of memory. If you already have [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and [Vagrant](https://www.vagrantup.com/downloads.html) installed, the easiest way is to use the built-in Vagrant script:

    git clone https://github.com/omec-project/bess.git
    cd bess/env
    vagrant up

Vagrant will automatically provision the VM and install all the dependencies for you. The cloned BESS codebase in the host machine is mapped to `/opt/bess` in the VM. You should be able to build BESS in the VM:

    vagrant ssh
    cd /opt/bess
    ./build.py

This should build BESS for you. You should be able to [start up BESS and run a sample configuration](https://github.com/omec-project/bess/wiki/Build-and-Install-BESS#start-up-bess-and-run-a-sample-configuration).

# Host configuration

BESS runs best under 64-bit Ubuntu 20.04 LTS. It's easiest to start with a fresh install of the operating system.

## Clone BESS

Once you have your host configured, go ahead and clone the BESS codebase and cd to the new directory:

    git clone https://github.com/omec-project/bess.git
    cd bess/

## Install dependencies

On Ubuntu 20.04 you can install all of the BESS build dependencies with the following commmands:

```
sudo apt install -y apt-transport-https g++ libunwind-dev liblzma-dev libpcap-dev libssl-dev libnuma-dev \
                    libgflags-dev libgoogle-glog-dev libgraph-easy-perl libgtest-dev libgrpc++-dev \
                    libprotobuf-dev libc-ares-dev libbenchmark-dev make meson pkgconf \
                    protobuf-compiler-grpc zlib1g-dev python3-pip
sudo pip install grpcio protobuf scapy iptools psutil pyroute2
```

## Start hugepages

Every time you reboot the system, you have to set up hugepages. Note that this step is not just for installation! Every time you reboot and want to use bess, you need to run the following:

    # For single-node systems
    sudo sysctl vm.nr_hugepages=1024

    # For multi-node (NUMA) systems
    echo 1024 | sudo tee /sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages
    echo 1024 | sudo tee /sys/devices/system/node/node1/hugepages/hugepages-2048kB/nr_hugepages

## And build!

Return to your `bess/` directory (the downloaded, cloned repository) and run `sudo ./build.py`. This should build BESS for you.

# Start up BESS and run a sample configuration

Assuming building BESS was successful, you should now be ready to use bessctl to start up a bessd switch and configure it. Here's what to do from your `bess/` directory:

    $ cd bessctl/
    $ ./bessctl
    Type "help" for more information.
    Connection to localhost:10514 failed
    Perhaps bessd daemon is not running locally? Try "daemon start".
    <disconnected> $

You will now enter a command line interface. Don't worry about the `Connection to localhost:10514 failed` warning; it just tells you that the BESS daemon (bessd) is not running. Here's how to start bessd:

    > daemon start

You should now see a command prompt that says `localhost:10514`. This means that you have successfully started a bessd instance (which is currently forwarding no packets) and that your bessctl instance is communicating with bessd over a local socket. To make your bessd instance forward some packets, try running a sample script!

    > run samples/acl
    > monitor pipeline

`run samples/acl` (located at `bessctl/conf/samples/acl.bess` file) starts up a sample configuration of modules. bessd is not connected to any network interface cards or VMs so it creates its own packets to forward using a Source module; it then forwards them through an ACL module which filters out half of the packets (those that match a blacklisted term). `monitor pipeline` is a quick way to see how packets are flowing in your bessd configuration -- you can always type monitor pipeline to see all of the modules and ports in the system and how many packets per second are flowing through them.

![Visual display from bessctl](https://github.com/omec-project/bess/wiki/img/screenshot_acl_pipeline.jpeg)

To experiment more with bessctl, you might try running some other configurations (`run samples/` and tab will show you a list of auto-complete options to play with) or type `help` to get a list of available commands.

# Congrats! You're running BESS!

From here, we recommend that you learn how to [write your own BESS configuration scripts](https://github.com/omec-project/bess/wiki/Writing-a-BESS-Configuration-Script) (so that you can choose from your own modules and connect them together how you want).