This documentation will walk you through the basic steps to get your Giant Board up and running.

---
Making a bootable microSD for the Giant Board
---

In this guide we'll go over how to get your Giant Board up and running! The steps to get up and running are simple. For this guide you'll need a microSD that is at least 1GB in size and a program called BalenaEtcher. Using BalenaEtcher is one of the easiest ways to write device images to a microSD card. BalenaEtcher is supported on Linux, macOS, and Windows 10.

1\. Download Balena Etcher at this link [https://www.balena.io/etcher/](https://www.balena.io/etcher/).

2\. The next step will be to download an image that will be written to your microSD card. You can download a Giant Board device image from the link below. [ftp://45.33.18.55/](http://45.33.18.55/)

3\. Once you have the Balena Etcher installed and the device image downloaded, you may now open Balena Etcher and insert your microSD into your computers media slot, or a USB media reader/writer.

4\. After you have Balena Etcher open you first want to click on the select images button.

![](images/selectimage.png)

5\. You then want to navigate to your downloads or where ever you chose to save your image and select the disc image file or ZIP file. The image doesn't need to be extracted for it to be written.

![](images/selectfille.png)

6\. In the next step, pay close attention. You will now need to select which drive to write your new image too. Please double check that you have a green check next to the correct drive! Once you've done that, you can click continue and move onto the next step.

![](images/selectdrive.png)

7\. We're now ready to flash your new device image to you drive! Check over the names of the image and drive to make sure they are still the same as the ones you selected. Once you're sure, hit the flash button and wait for the process to complete. Balena Etcher will first write the image to the drive and then verify it afterwards. This may take several minutes to complete.

![](images/clickflash.png)

You can now remove the drive from your computer and put your newly flashed microSD into your Giant Board, and continue on to using it!

---
How to boot and login to your Giant Board.
---

Once you have written the device image to the micro SD card from the previous guide, you can now insert the card in the micro SD card slot on the bottom of the Giant Board. You're now ready to power your board and login via the USB serial console.  

Depending on the operating system you use, there are a few programs you can use to access the USB serial console. If you're on Windows 10, one of the easiest programs to use it putty. You can download putty from the link below. [https://www.putty.org/](https://www.putty.org/).

If you are on linux, you should be able to use the ssh commands in linux to access it.  

Once you have finished installing putty, if you're on Windows, its now time to plug the Giant Board into a USB port on your computer. A few moments after you plug the device in you should here the USB chime in Windows. This is a good sign that things are working properly. If you open up the Windows Device Manager you should be able to look at the **ports** section of the devices to see what COM port the Giant Board is on. It should look something like the image below.

![](images/devicemanager.png)

In my case, the Giant Board is on COM14, so now we'll which port we need to type into putty to access the serial console. We can now open putty and connect to the Giant Board! To connect to the Giant Board on COM14 we need to set the **Serial line** to **COM14** and set the speed to **115200**. After that you can click open and you should be presented with a login screen for the Giant Board!

![](images/putty2-2.png)

You should now see something like the image below

![](images/login.png)

The default username name is **debian** and the default password is **temppwd**. Once you type that in you will be greeted by the Giant Board console! You can now configure and setup various things on the Giant Board using our other guides. Its recommended that you change your password and the root password **immediately**. You can do so by typing:

```
passwd
```

It will prompt you for the current password which is **temppwd** and whatever password you would like. Once you change the debian user's password you should also change the root password. You can switch over to the root user with the command

```
su root
```

It will ask you for the root password which is **root**. From there you can retype the command used to change the password like before and set the root password to something of your choice.


---
How to expand the file system to the microSD card.
---

Before you can really start getting to work on your new Giant Board, we first need to expand the root file system so you have some space for programs and applications. To expand the storage you can run the included script called grow\_sd.sh. To run the script, type or copy the command below. Your Giant Board will reboot automatically once it had completed expanding the partition and root file system.

```
sudo /usr/bin/grow_sd.sh
```

After the reboot you should be able to now see your full drive capacity by typing

```
df -h
```

That's it! Your Giant Board is now setup and ready to be used! You can learn more about how to setup other things on the Giant Board by looking at our other guides on the docs home page.
