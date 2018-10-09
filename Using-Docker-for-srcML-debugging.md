Docker can be used to debug srcML on any linux platform from a Mac, Windows, or another Linux platform.

## Docker setup

You will need to install Docker. From [Docker.com](https://www.docker.com) get the [Docker Community Edition](https://www.docker.com/community-edition) for your platform, and install. You will need to login with a Docker id, and that can be set up using the app (it will prompt you).

The Docker package provides a Docker engine (whale icon). You can manage this via the command line, or graphically via Kitematic. Recommend that you install Kitematic.

Bash completion is highly recommended as it works for service names. For macOS, follow these [directions](http://blog.alexellis.io/docker-mac-bash-completion/). Note that these directions use the docker completion that is in the Docker.app, and is more complete. Bash configuration changes described in the directions should be done to a .bash_profile file and not .bashrc on maxOS.

## Command-Line Tools

Basic tools are:

* docker - Based on ```Dockerfile```, one for each platform and use. Build Docker images, run and shell into Docker containers
* docker-compose - Based on ```docker-compose.yml``` files. Allows you more easily manage containers created for specific purposes

## srcML Docker setup

Need the srcML Docker repository:

```bash
git clone https://github.com/srcML/DockerImages.git
```

All of the following scenarios are based on starting in the root directory of the DockerImages working copy, e.g.,

```bash
cd DockerImages
```

These scenarios are based on the ```build``` Dockerfile and docker-compose.yml files. For these, you will need to provide the srcML code that will be built. By default, it looks for a ```~/srcML``` directory in the host for the source code.

Inside of the docker containers, the following directories are srcML specific:

* /srcML - The source code that is being built. This is a read-only volume that is shared with the ~/srcML directory on your host machine. Changes you make in ~/srcML on the host (e.g., trace output) will be reflected in this directory in the docker container
* /srcML-build - Where the build for srcML takes place

## Scenario: Build srcML for a Linux distribution from the current (~/srcML) source

* Move to the directory of the docker compose build file
```bash
cd compose/build
```

### Creating the container

* Bring up the container with the Linux distribution that you want. Note: tab completion is your friend

```bash
docker-compose up ubuntu_16.04_x86_64
```

* Wait for it to build. You know when it is done when you see:

```bash
-- Removed runtime path from "/usr/local/bin/srcml"
```

### Working in the container
* In another shell you can then run a bash shell in the container that you just started. Again, tab completion is your friend.

```bash
docker exec -it srcml_debug_ubuntu_16.04_x86_64_1 /bin/bash
```

Note that the build docker-compose file appends ```srcml_debug_``` before the o.s. name (???), and appends ```_1``` after it (if you only have one container of that service running)

## Scenario: Build srcML in all (supported) Linux distributions

Do as for an individual Linux distribution above, but use

```bash
docker-compose up
```

## Scenario: Run srcML on a Linux distribution

See above for how to get a bash shell into the o.s. of your choice

* Run srcML on text:

```bash
srcml --text="a;" --language=C++
```

* Run srcml on a file local to that container. E.g., run srcml  on the /usr/include directory

```bash
srcml /usr/include
```

* Rebuild srcML

```bash
cd /srcML-build
make -j install
```

* Try changes to the srcML source code on that o.s.

  Changes to your local ~/srcML are reflected in the /srcML of your target o.s.

  So edit the code on your local machine, then just rebuild srcML.

## Tips and Hints

* When a container is running and you put your local machine to sleep the time may be incorrect in the container. So far, we have not found a single command to change the time of any container (based on o.s. and installed packages). Best is to shut it down and restart the container.

* You can stop a container via Kitematic, or if you start it on the command line via Ctrl-C. A single Ctrl-C takes a while (timeout issues), so go ahead and type it twice. Note that this stops it, and starting it back up will not correct things such as time skew. One command to use is the ```prune``` option:

```bash
docker system prune
```

* Docker can take a lot of disk space for images. The ```prune``` command is a good way to keep this under control.

## ```image``` vs ```build```

The docker-compose.yml files set up containers. These containers are based on o.s. images. There are two ways to refer to the image:

There are standard images at [hub.docker.com](https://hub.docker.com/u/srcml/). These are referred to as:

```
image: srcml/ubuntu_x86_64_base:17.10
```

Debugging the build environment is more difficult since the Dockerfile for that build is used. You can always shell into the container and try to install/remove packages. Note that the build environment is based on a Dockerfile

```
build: ../../ubuntu/17.10/64bit/base
````

Note: These are moving out of the srcML/DockerImages repository, and will only be available in the srcML/Docker repository, via URL or local path.