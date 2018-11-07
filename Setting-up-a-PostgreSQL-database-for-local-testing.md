## Prerequisites
1. Windows 10 Professional with a CPU supporting virtualization features OR Mac OSX 10.11 OR a Linux distribution with a CPU that supports virtualization features

## Setting up a local PostgreSQL test environment
1. Sign up for Docker and download Docker Desktop: https://www.docker.com/products/docker-desktop
1. Once docker is installed, run the following command to download the postgres container template. 
    * `docker pull postgres:10-alpine`
1. Download and install pgAdmin 4: https://www.pgadmin.org/download/
1. Run the following command to create a postgres container, replacing 'mysecretpassword' with an arbitrary password to connect to postgres with.
    * `docker run --name anywhere-postgres --publish 5432:5432 -e POSTGRES_PASSWORD=mysecretpassword -d postgres:10-alpine`
        * 'docker run': Runs a process in an isolated container.
        * '--name': Designates the container's name.
        * '--publish': Maps an external port to an internal port in the container. Without this, the container will have no external access.
        * '-e': Allows you to set environmental variables published by the container. The environmental variables are created during container template creation.
        * '-d': Daemonizes the container, causing it to run as a background process.
        * 'postgres:10-alpine': Defines the container template to use for the container.
1. Run the command `docker ps` to list out the current running containers on your system. Verify that the 'anywhere-postgres' containers STATUS is listed as up.
1. Start pgAdmin, right-click on 'Servers' in the left pane, then select 'Create > Server...'
1. Under the General tab, give the server a memorable name, like 'anywhere-postgres'.
1. Under the Connection tab, set 'Host name/address' to 'localhost', and 'Password' to the 'mysecretpassword' password you set while creating the postgres container with Docker.
1. Click 'Save'
1. Right-click the new server and select 'Connect Server'. You'll be prompted for the 'mysecretpassword' password.

## Notes
### General notes
* Use `docker ps -a` to get a list of all the containers on your system.
* You can use the commands `docker stop anywhere-postgres` and `docker start anywhere-postgres` to stop or start the 'anywhere-postgres' container.

### Notes for Windows
* Docker for Windows install guide: https://docs.docker.com/docker-for-windows/install/
* On Windows, Docker sets up a Hyper-V virtual machine on install to run docker containers on.
* After Hyper-V is enabled, VirtualBox no longer works, but any VirtualBox VM images remain. The inverse is also true. Installing VirtualBox after Hyper-V will make any Hyper-V/Docker images no longer work.

### Notes for OSX
* Docker for OSX install guide: https://docs.docker.com/docker-for-mac/install/
* For OSX, VirtualBox prior to version 4.3.30 must NOT be installed (it is incompatible with Docker for Mac). If you have a newer version of VirtualBox installed, it’s fine.
