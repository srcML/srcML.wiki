The virtual machines are hosted on `srcml@eames.sdml.cs.kent.edu`. They are used for creating and testing installers on the supported platforms, as well as running nightly CDash tests. The nightly tests run from approximately 12AM-5AM, so during this time please do not suspend the VMs or modify the state of the srcML repository on them.


## Properties and Library Versions
Sometimes tests fail only on certain platforms, which makes for difficult debugging. Below is a table of important properties and versions of libraries used to narrow down these platform-specific (or virtual-machine-specific) problems. 

| VM | 32 or 64 bit | host name | boost version | libcurl version | libarchive version |
| ---- | ---- | ---- | --- | --- | --- |
| Fedora 20 Build | 64 | fedora20build64 | 1.54.0 | | 3.1.2 |
| Fedora 20 Build | 32 | fedora20build | 1.55.0 | 7.32.0 | 3.1.2 |
| Fedora 21 Build | 64 | fedora21build64 | | | |
| Fedora 21 Build | 32 | fedora21build | | 7.32.0 | |
| Mint 13 Build | 64 | mint13build64 | 1.55.0 | 7.22.0 | 3.0.3 |
| Mint 13 Build | 32 | mint13build | 1.55.0 | 7.22.0 | 3.0.3 |
| Mint 17 Build | 64 | mint17build64 | 1.55.0 | 7.35.0 | |
| Mint 17 Build | 32 | mint17build | 1.55.0 | 7.35.0 | 3.1.2 |
| Mint 17.1 Build | 64 | mint171build64 | 1.57.0 | 7.35.0 | 3.1.2 |
| Mint 17.1 Build | 32 | mint171build | 1.57.0 | 7.35.0 | 3.1.2 |
| OpenSUSE 13.1 Build | 64 | suse13build64 | 1.55.0 | 7.42.1 | 3.1.2 |
| OpenSUSE 13.1 Build | 32 | suse13build | 1.55.0 | 7.42.1 | 3.1.2 |
| OpenSUSE 13.2 Build | 64 | suse132build64 | 1.57.0 | 7.42.1 | 3.1.2 |
| OpenSUSE 13.2 Build | 32 | suse132build32 | 1.57.0 | 7.42.1 | 3.1.2 |
| Ubuntu 12.04 Build | 64 | ubuntu12build64 | 1.55.0 | 7.22.0 | 3.0.3 |
| Ubuntu 12.04 Build | 32 | ubuntu12build | 1.55.0 | 7.22.0 | 3.0.3 |
| Ubuntu 14.04 Build | 64 | ubuntu14build64 | 1.55.0 | 7.35.0 | 3.1.2 |
| Ubuntu 14.04 Build | 32 | ubuntu14build | 1.55.0  | 7.35.0 | 3.1.2 |
| Ubuntu 16.04 Build | 64 | ubuntu16build64 | 1.61.0  | 7.47.0 | |


## How to start, use, and suspend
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

Once a machine has been started, you can ssh into it as root. A password isn't required for this step if you are on `srcml@eames.sdml.cs.kent.edu` because it uses ssh keys. For instance, to log into the Fedora Linux 20 Build (64-bit) once it has started, run the command:

`ssh root@fedora20build64`

The naming convention for the host name is, in all lower-case letters, the linux distribution first (omitting the name "Linux"), the version, whether it is a build or test machine, and optionally "64" if it is a 64-bit machine. The host name for each machine is given in the properties and library versions table. See the troubleshooting section if you can't ssh using a valid host name. 

Now you're logged into the VM. Woohoo! Let's all have a piece of cross-platform integration cake :cake:. On all of the machines, the source code repository is located in `/srcML`, and the build directory is located in `/ci-build`. When running make, try to keep the maximum threads at a limit of 2 (`make -j2`). Note that the `/srcML` repository is cleaned and updated nightly, so **any changes made that are not pushed to the main repository will be lost every night**. 

Once finished, `exit` from the virtual machine, and don't forget to suspend it using the `prlctl suspend` command with the name of the machine in quotes. For example,

```prlctl suspend "Fedora Linux 20 Build (64-bit)"```

Finally, now all VMs are suspended, `exit` from `srcml@eames.sdml.cs.kent.edu`.


## Executing on multiple or all VMs consecutively

There's a convenient script for starting or suspending all or some of the virtual machines, as well as for executing a command on all or some of them. It uses string matching to determine which machines it should work on, but if nothing is specified, it will consecutively run through every virtual machine.

The script to start or suspend the machines is `/srcML/virtual_machines/prlctlall.py`. The given examples are run from the `/srcML/virtual_machines` directory. It optionally takes the strings used to match against the names of the virtual machines, as well as the command to `prlctl` to use. For example,

- `./prlctlall.pt --mint --build --17 start` runs the `prlctl start` command for all of the Mint Build virtual machines that are either versioned 17 or 17.1, 32 or 64 bit..
- `./prlctlall.pt --fedora --build --~64 start` starts up all of the Fedora Build machines, from any version, but does not including the 64-bit ones.
- `./prlctlall.py --mint --build --13 suspend` suspends all of the Mint 13 Build machines
- `./prlctlall.py start` starts every VM. This is possible, but not advisable. It's best to only keep a few machines running at a time.


The script to execute a command on the machines is `/srcML/virtual_machines/sshall.py`. It also optionally takes the strings used to match against the names of the virtual machines, as well as the command to the machine to be executed. It requires that the machines it matches are running, and not suspended. The following examples assumes that condition,

- `./sshall.py --mint --13 --build 'bash -c "g++ boostversion.cpp && ./a.out"'` compiles a file, which exists on the machines already, and executes it on the Mint 13 Build 32 and 64-bit systems
- `./sshall.py --ubuntu --~64 --build 'bash -c "/ci-build/bin/srcml --version"'` runs `srcml --version` on all of the 32-bit Ubuntu machines

Since these scripts are from the srcML repository on `srcml@eames.sdml.cs.kent.edu`, if you notice they are out of date or not working, try a `git pull` to get the latest version. There are more examples of how to use these scripts in the `/srcML/virtual_machines` directory, especially the scripts `build_srcML`, `cli_srcML`, `copy_all`, `test_srcML`, and `update_vms`. 


## Troubleshooting


**I ran `ssh root@vmHostName` and it still won't connect, even though `prlctl` says the VM is running.** Occasionally the IP address of the VM will change and this happens. The host names with their respective IP addresses are in `/Uers/srcml/.ssh/config` on eames and can be updated with the new IP address. So the next question becomes, how to get the new IP address if you can't ssh into the VM? On your local machine, run the command `open vnc://eames.sdml.cs.kent.edu`. This will open up the GUI desktop for eames. Log in with the credentials for the srcml user account. From here, you can access the Parallels Desktop GUI which has the VM running. Open the terminal for the VM through the Parallels Desktop GUI and execute `ifconfig` to get the IP address. Copy it and replace the IP address given in `/Uers/srcml/.ssh/config` on eames for that VM. Exit screen sharing, ssh back into eames, and try again. 