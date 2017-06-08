Docker can be used to debug srcML on any linux platform from a Mac, Windows, or another Linux platform.

## Docker setup

You will need to install Docker. From [Docker.com](https://www.docker.com) get the [Docker Community Edition](https://www.docker.com/community-edition) for your platform, and install.

The Docker package provides a Docker engine (whale icon). You can manage this via the command line, or graphically via Kitematic. Recommend that you install Kitematic.

Bash completion is highly recommended. For macOS, follow these [directions](http://blog.alexellis.io/docker-mac-bash-completion/). Note that these directions use the docker completion that is in the Docker.app

## Command-Line Tools

Basic tools are:

* docker - Based on ```Dockerfile```, one for each platform and use. Build Docker images, run and shell into Docker containers
* docker-compose - Based on ```docker-compose.yml``` files. Allows you more easily manage containers created for specific purposes

## srcML Docker setup

Need the srcML Docker repository:

```bash
git clone https://github.com/srcML/Docker.git
```

All of the following scenarios are based on starting in the root directory of the Docker working copy, e.g.,

```bash
cd Docker
```

Note for the following scenarios you will want to provide the srcML code that will be used. To do so, make sure you have a srcML source-code directory at the same filesystem level as the srcML Docker git repository directory, e.g., ```~/Docker``` and ```~/srcML```

## Scenario

Say you want to run srcml on a 
```bash
# Need the srcML Docker repository
git clone https://github.com/srcML/Docker.git
# Move to the docker compose build file
cd Docker/compose/build
# Bring up the container
# Note: tab completion is your friend
docker-compose up ubuntu_16.04_x86_64
# ... Wait for it to build. You know when it is done when you see:
# ...     -- Removed runtime path from "/usr/local/bin/srcml"
# Run a bash shell in that container
docker exec -it build_ubuntu_16.04_x86_64_1 /bin/bash
# Run srcML  on the /usr/include directory (which has the symbolic link to the parent)
srcml /usr/include
```