This collection of guides goes over the basics of building custom device images for the Giant Board

---
Downloading tools and setup
---

The tools used in this guide are a set of scripts created specfically for creating custom Debian device images for the Giant Board.

To get started on customizing your own Giant Board images, you first need download the tools from github.  

```
git clone https://github.com/Groboards/giantboard-tools.git
```

After downloading you want to then enter the directory **giantboard-tools.**

```
cd giantboard-tools
```

Once in the directory you then need to make the command line menu script executable. You can do that by typing the command below.

```
chmod +x build_menu.sh
```

We're now ready to launch the build menu script. You can launch the build menu script using the command below.

```
./build_menu.sh
```

When the build menu opens you will be presented with 9 options for building various parts of the Giant Boards operating system. It should look something like this.

![](images/buildmenu-1.png)

To get started on building these, we first need to run command number 1, its called **Setup Build Enviroment**. This will download, install, and setup all the tools and directories needed for building the different parts of the OS.  
  
Once that has completed, you should be all set to build any single part of the OS. We also have other guides on editing the kernel, rootfs, overlays and more information on the home docs page. Keep in mind that you must build each part to have a fully working image.


---
Customizing the kernel
---

To customize the Giant Board kernel you first want to run the build menu command

```
./build_menu.sh
```

On the first build of the kernel select option 4 to download and prepare the kernel.

![](images/customizekernel.png)

After selecting option 4, the automated script will download the kernel and begin patching some various items needed by the Giant Board. Once that is complete you will be presented with the kernel config menu and should look something like the image below.

![](images/kernelconfig.png)

In this menu you can enable and disable all of the Giant Board kernel features. Once you've made the changes that you would like, you can select exit and it will ask you if you want to write your changes to the .config file, select yes. From there the kernel should continue building and notifiy you when its complete.

---
title: "Modifying the rootfs"
date: "2019-02-20"
---

To begin manually modifing the debian root file system, you first want to run the build menu command.

```
./build_menu.sh
```

![](images/customisrootfs.png)

Selecting option 7 will open a live chroot prompt into the root filesystem. From here you can add, remove, and customize things however you see fit. Typing `exit` in the terminal will bring you back to your normal terminal.
