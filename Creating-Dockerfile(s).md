Some guidelines for the Dockerfile(s) that we have build
# Docker
Docker images for srcML build and test

# Docker Style

## Dockerfile

* Use ENV variables when data is repeated often, or you may want to override
when running. E.g.,

```Dockerfile
# Download, build, and install boost from source
ENV BOOST_MINOR_VERSION 64
RUN mkdir /boost-Build \
    && curl -L https://github.com/boostorg/boost/archive/boost-1.${BOOST_MINOR_VERSION}.0.tar.gz | \
    ...
```

* As in the previous example, download and install directly instead of storing in a local .tar.gz file

* Use curl instead of wget. ```curl -L``` will follow redirects just like wget does. Also, curl has a cleaner verbose output.

* RUN should include download, build, install, and removal of intermediate files all in one. As the Docker documentation states "&& is your friend". This means the downloaded build files will not be saved in the image.

# Docker Compose

* Limit docker-compose.yml to a single file per purpose

# Needed packages

* libxml2-utils - For xmllint, used in ctest for CLI testing (many failed test cases if not installed)

# Standard Steps

## cmake

```Dockerfile
# Download and install a newer binary version of cmake
ENV CMAKE_BIN_URL https://cmake.org/files/v3.8/cmake-3.8.1-Linux-x86_64.tar.gz
RUN curl -L $CMAKE_BIN_URL | tar xz --strip-components=1 -C /usr/local/
```
