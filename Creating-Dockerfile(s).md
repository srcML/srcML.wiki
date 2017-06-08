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

## Boost 64

```Dockerfile
# Download, build, and install boost from source
ENV BOOST_MINOR_VERSION 64
RUN mkdir /boost-Build \
    && curl -L https://github.com/boostorg/boost/archive/boost-1.${BOOST_MINOR_VERSION}.0.tar.gz | \
    tar xz --strip-components=1 -C /boost-Build \
    && cd /boost-Build \
    && ./bootstrap.sh --with-libraries=program_options,filesystem,thread,date_time \
    && ./b2 link=static cxxflags="-fPIC -static -Wl,--whole-archive" threading=multi install \
    && rm -fR /boost-Build
```

## Boost 55

```Dockerfile
# Download, build, and install boost from source
ENV BOOST_MINOR_VERSION 55
RUN mkdir /boost-Build \
    && curl -L https://github.com/boostorg/boost/archive/boost-1.${BOOST_MINOR_VERSION}.0.tar.gz | \
    tar xz --strip-components=1 -C /boost-Build \
    && cd /boost-Build \
    && ./bootstrap.sh --with-libraries=program_options,filesystem,thread,date_time \
    && ./b2 link=static cxxflags="-fPIC -static -Wl,--whole-archive" threading=multi install \
    && rm -fR /boost-Build
```

## ANTLR

```Dockerfile
# libantlr packages for this platform do not build with -fPIC
# Download, build, and install antlr from source
ENV ANTLR_SRC_URL http://www.antlr2.org/download/antlr-2.7.7.tar.gz
RUN curl -L $ANTLR_SRC_URL | tar xz -C / \
    # Build and install antlr library (libantlr) from source
    && cd antlr-2.7.7 \
    # Compile with -fPIC by changing line 59 in scripts/cxx.sh.in
    && sed -i -e '59s/-pipe/-pipe -fPIC/' scripts/cxx.sh.in \
    # Replace EOF with 1 on line 475 of CharScanner.hpp
    && sed -i -e '474s/= EOF/= 1/' lib/cpp/antlr/CharScanner.hpp \
    # Insert #include <string.h> in CharScanner.hpp
    && sed -i -e '1 i\#include <string.h>' lib/cpp/antlr/CharScanner.hpp \
    # build and install
    && ./configure --disable-examples && make install \
    && cp antlr.jar /usr/share/java/. \
    # remove build files
    && rm -fR /antlr-2.7.7
# for some reason, install does not setup classpath correctly
ENV CLASSPATH /usr/share/java/antlr.jar
```

## srcML

```Dockerfile
# Download, build, and install srcML from source
ENV SRCML_SRC_URL http://131.123.42.38/lmcrs/beta/srcML-src.tar.gz
RUN curl -L $SRCML_SRC_URL | tar xz -C / \
    && mkdir srcML-Build \
    && cd srcML-Build \
    && cmake ../srcML-src \
    && make install \
    && ldconfig \
    && rm -fR /srcML-Build /srcML-src
```