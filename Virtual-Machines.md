The virtual machines are hosted on `srcml@eames.cs.kent.edu`. They are used for creating and testing installers on the supported platforms, as well as running nightly CDash tests. The nightly tests run from approximately 12AM-5AM, so during this time please do not suspend the VMs or modify the state of the srcML repository on them.

### How to start, use, and stop
The VMs use Parallels and so can be accessed using the command `prlctl`. This document describes all the commands needed to work with the VMs, but you can read about `prlctl` in much more detail from the pdf of the [reference manual](http://download.parallels.com/desktop/v9/ga/docs/en_US/Parallels%20Command%20Line%20Reference%20Guide.pdf).

List all of the VMs with the command `prlctl list --all`, which will show the following information:
```bash
UUID                                    STATUS       IP_ADDR         NAME
{ef8c9321-c81e-418d-92ed-c2f8ac36a8ae}  suspended    -               Fedora Linux 20 Build
{bbece8f7-54f8-4b76-80b4-7e1e0e887874}  suspended    -               Fedora Linux 20 Build (64-bit)
{b016794a-55fb-407c-a9d7-f694e5c12426}  suspended    -               Fedora Linux 20 Test
{fbc87f9d-4322-4cd5-9540-5c7a596703e8}  suspended    -               Fedora Linux 20 Test (64-bit)
{17ed60fd-648c-4af5-a984-a9325c58fe17}  suspended    -               Fedora Linux 21 Build
{ea931bdc-587b-44d1-adb1-add4c7d9d14f}  suspended    -               Fedora Linux 21 Build (64-bit)
{7224df79-42cd-4817-b5ee-e4ef574a2d9e}  suspended    -               Fedora Linux 21 Test
{915d39c5-db30-4b8e-8ec2-546d7f704114}  suspended    -               Fedora Linux 21 Test (64-bit)
{4879c744-9813-4528-9207-f38318105044}  suspended    -               Mint Linux 13 Build
{08914d74-f4fc-434f-9e68-f45ba6cb26d3}  suspended    -               Mint Linux 13 Build (64-bit)
....
```
The STATUS indicates whether the VM is suspended or running. **Don't run more than a few VMs at a time.** If you want to start another VM, suspend whatever else is running. The NAME is what will be used to start or suspend the machine. The NAME of the VM is based on the linux distribution, whether it is a Build or Test machine, and whether it is 32 or 64-bit. Any name doesn't have "(64-bit)" is 32-bit.

The Build machines have the necessary software support for building the source code (e.g., cmake, g++, libxml, etc.) and running the unit tests. Because of this, the nightly unit tests are run on the Build machines. The Test machines (perhaps a more appropriate name would be Installer machines) intentionally do not have the software support for building the source code. They are designed to be a blank-slate machine for dropping the srcML installers in order to test the installers. So unless you are doing work with the installers, you probably want to use a VM which has the word "Build" in it.

Now you have an idea of what VMs are running or are suspended, as well as the name of the machine and what that means. To start a machine, use the name as given from the above commanding quotes with the `prlctl start` command. For example,

```prlctl start "Fedora Linux 20 Build (64-bit)"```

Once a machine has been started, you can ssh into it as root. A password isn't required for this step if you are on `srcml@eames.cs.kent.edu` because it uses ssh keys. For instance, to log into the Fedora Linux 20 Build (64-bit) once it has started, run the command:

`ssh root@fedora20build64`

The naming convention for the host name is, in all lower-case letters, the linux distribution first (omitting the name "Linux"), the version, whether it is a build or test machine, and optionally "64" if it is a 64-bit machine. The host name for each machine is given in the next section.

Now you're logged into the VM. Woohoo! Let's all have a piece of cross-platform integration cake :cake:. On all of the machines, the source code repository is located in `/srcML`, and the build directory is located in `/ci-build`. When running make, try to keep the maximum threads at a limit of 2 (`make -j2`). Note that the `/srcML` repository is cleaned and updated nightly, so **any changes made that are not pushed to the main repository will be lost every night**. 

Once finished, `exit` from the virtual machine, and don't forget to suspend it using the `prlctl suspend` command with the name of the machine in quotes. For example,

```prlctl suspend "Fedora Linux 20 Build (64-bit)"```

Finally, now all VMs are suspended, `exit` from `srcml@eames.cs.kent.edu`. 


### Properties and Library Versions
Sometimes tests fail only on certain platforms, which makes for difficult debugging. Below is a table of important properties and versions of libraries used to narrow down these platform-specific (or virtual-machine-specific) problems. 

| VM | 32 or 64 bit | host name | boost version | libcurl version | libarchive version |
| ---- | ---- | ---- | --- | --- | --- |
| Fedora 20 Build | 64 | fedora20build64 | | | |
| Fedora 20 Build | 32 | fedora20build | | 7.32.0 | |
| Fedora 21 Build | 64 | fedora21build64 | | | |
| Fedora 21 Build | 32 | fedora21build | | 7.32.0 | |
| Mint 13 Build | 64 | mint13build64 | | 7.22.0 | |
| Mint 13 Build | 32 | mint13build | | 7.22.0 | |
| Mint 17 Build | 64 | mint17build64 | | 7.35.0 | |
| Mint 17 Build | 32 | mint17build | | 7.35.0 | |
| Mint 17.1 Build | 64 | mint171build64 | | 7.35.0 | |
| Mint 17.1 Build | 32 | mint171build | | 7.35.0 | |
| OpenSUSE 13.1 Build | 64 | suse13build64 | | 7.42.1 | |
| OpenSUSE 13.1 Build | 32 | suse13build | | 7.42.1 | |
| OpenSUSE 13.2 Build | 64 | suse132build64 | | 7.42.1 | |
| OpenSUSE 13.2 Build | 32 | suse132build32 | | 7.42.1 | |
| Ubuntu 12.04 Build | 64 | ubuntu12build64 | | 7.22.0 | |
| Ubuntu 12.04 Build | 32 | ubuntu12build | | 7.22.0 | |
| Ubuntu 14.04 Build | 64 | ubuntu14build64 | 1.55.0 | 7.35.0 | |
| Ubuntu 14.04 Build | 32 | ubuntu14build | | 7.35.0 | |
| Ubuntu 16.04 Build | 64 | ubuntu16build64 |  | 7.47.0 | |