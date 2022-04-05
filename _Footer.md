# Docker Container Lifecycle 

Containers are very fast and boot up quickly because they don't need the extra load of a hypervisor in comparison to the virtual machines because they run directly within the host machine's kernel. 
Since the Host machine already has the Linux kernel it uses that kernel and rest (around ~10%) of the application specific binaries and libraries are only imported. This is the reason Docker images and containers are so lightweight. 

<p align="center"> <img src="https://images.idgesg.net/images/article/2017/06/virtualmachines-vs-containers-100727624-large.jpg" width="600" height="400"> </p>

Now first let's understand the Docker Container Lifecycle.

<p align="center"> <img src="https://github.com/tanya-sapra/Demo-Lab/blob/main/images/Lifecycle.png" width="600" height="400"> </p>

## Docker Container Lifecycle Management

When you work with containers, there are different states that you will come across. The states are as follows, and we will discuss all this in this lab:
1. Created: The container is only created but it has not yet started
2. Running: The container is running with all its processes
3. Paused: The process inside the container have been paused
4. Stopped: The process inside the container have been stopped 
5. Deleted: The container is in a dead state

## Docker Kill

the `docker kill` command kills the main process inside the container with the SIGKILL signal.


## Docker Pause vs Kill

`docker Pause` command suspends all processes in the specified containers but the it does not leave the network of the host. Hence the IP of the container would be still retained when the container is unpaused again.
While with the `docker kill` command since the main process is killed, hence when you re-launch a container from the same image a new IP would be assigned and you might not be able to get the same IP as before.

<p> <img src="https://raw.githubusercontent.com/covidboy/code/main/example.png" width="300" height="150"> </p>


