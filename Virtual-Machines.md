The virtual machines are hosted on srcml@eames.cs.kent.edu. They are used for creating and testing installers on the supported platforms, as well as running nightly CDash tests.

Sometimes tests fail only on certain platforms, which makes for difficult debugging. Below is a table of important properties and versions of libraries used to narrow down these platform-specific (or virtual-machine-specific) problems. 

| VM | 32 or 64 bit | boost version | libcurl version | libarchive version |
| ---- | ---- | ---- | --- | --- |
| Fedora 20 Build | 64 | | | |
| Fedora 20 Build | 32 | | 7.32.0 | |
| Fedora 21 Build | 64 | | | |
| Fedora 21 Build | 32 | | 7.32.0 | |
| Mint 13 Build | 64 | | 7.22.0 | |
| Mint 13 Build | 32 | | 7.22.0 | |
| Mint 17 Build | 64 | | 7.35.0 | |
| Mint 17 Build | 32 | | 7.35.0 | |
| Mint 17.1 Build | 64 | | 7.35.0 | |
| Mint 17.1 Build | 32 | | 7.35.0 | |
| OpenSUSE 13.1 Build | 64 | | 7.42.1 | |
| OpenSUSE 13.1 Build | 32 | | 7.42.1 | |
| OpenSUSE 13.2 Build | 64 | | 7.42.1 | |
| OpenSUSE 13.2 Build | 32 | | 7.42.1 | |
| Ubuntu 12.04 Build | 64 | | 7.22.0 | |
| Ubuntu 12.04 Build | 32 | | 7.22.0 | |
| Ubuntu 14.04 Build | 64 | 1.55.0 | 7.35.0 | |
| Ubuntu 14.04 Build | 32 | | 7.35.0 | |
| Ubuntu 16.04 Build | 64 |  | 7.47.0 | |
