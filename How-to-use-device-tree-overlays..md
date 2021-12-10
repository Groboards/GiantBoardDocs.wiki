These guides go over how to use overlays with FeatherWings and enable other interfaces on the Giant Board. This makes it easy to enable and disable hardware being used with Linux drivers. These guides also cover enabling SPI, I2C, I2S, UART and more using the included overlays. 

---
Using the Ethernet FeatherWing on the Giant Board
---

The easiest way to change the overlay options its to edit the uEnv.txt text file using this command

```
sudo nano /boot/uboot/uEnv.txt
```

When the file opens, it should look like this

![](images/edituenv.png)

You'll want to uncomment the **enable\_uboot\_overlays** as well as the line containing **GB-ETHERNET-FEATHERWING.dtbo** and it should look something like this.

![](images/uenv-etherent.png)

  
After that you can exit and save using **ctrl + x** and hit **Y** to accept to write the file. Before we reboot, lets edit one other file so when your Giant Board reboots, it will be connected to the internet. We need to edit network interfaces file using the command

```
sudo nano /etc/network/interfaces
```

You'll then want to add these lines just under the lines that are already in the file. This setups up the device in DHCP mode so it will automatically get an IP address from your router. This may not be desired as the IP address can change, making it difficult to access the device without knowing the IP. Below the DHCP setting are some commented out static IP settings. If you are a little familiar with networking, you can edit these settings to match your network and pick a desired static IP.

```
auto eth0
iface eth0 inet dhcp
#iface eth0 inet static
#        address 192.168.1.100
#        netmask 255.255.255.0
#        gateway 192.168.1.1
```

After changing this you will then need to power off the device and use a jumper wire to connect the interrupt pin on the Ethernet FeatherWing to a pin on the Giant Board before it will work. You need to connect the IRQ pin on the end of the Ethernet FeatherWing to the pin PD31 on the Giant Board.

![](images/IMG_20190221_164910285-1024x1024.jpg)

After you have the IRQ line connected to the Giant Board, you can now reboot! Once rebooted The u-boot overlay and Linux driver for the Ethernet FeatherWing should now load on boot. You should be able to test your internet connection by pinging google using this command:

```
ping -c 4 8.8.8.8
```

If everything is setup correctly you should be receiving responses back from the google servers.

That's it! You should now be all setup and online using the adafruit Ethernet FeatherWing!

---
Using the WiFi FeatherWing on the Giant Board
---

You'll then want to add the line **/overlays/GB-WIFI-FEATHERWING.dtbo** to the first **dtboverlay** variable. Which should look like the image below.

![](images/wififeatherwing.png)

After completing the steps above, we can now go over how to connect to a WiFi network using connman, which is pre-installed.

Once the reboot is complete, proceed to login and then type the command:

```
sudo connmanctl
```

You should see a connman command prompt and then you can type the following commands:

```
enable wifi
```

then wait for the response`**"Enabled wifi"**`

```
scan wifi
```

you should see the response`**"Scan completed for wif**i"` when the scan has completed.

In the next step you'll want to type:

```
services
```

There should be a list of nearby WiFi connections displayed after. You then want to copy the **wifi\_\*\_managed\_psk** of the network you want to connect to.

In the next step we want to enable the connection agent by typing the command:

```
agent on
```

Which should follow up with the response `**"Agent registered**`**"**

From here we can connect to the WiFi connection you copied earlier:

```
connect wifi_*_managed_psk
```

If everything connected properly, you should see the response **"**`**Connected**` **wifi\_\*\_managed\_psk"**. After you see this message, you should be connected to WiFi and it should connect automatically at reboot. We can now type **"quit"** in the command prompt to return to the normal terminal.

To verify if you are connected to the internet you can type:

```
ping -c 4 8.8.8.8
```

You should see a response back if everything is setup properly.

If you are experiencing random shutdowns when enabling or connecting to WiFi, you may need to connect a battery to the Giant Board. The Giant Board and the WiFi FeatherWing operate very close to the 450mA limit set while being powered over USB. Connecting a battery eliminates this issue and increases the limit.

---
Using the TFT FeatherWing on the Giant Board
---

You then want to uncomment the line containing **GB-24LCD-FEATHERWING.dtbo** like the image below.

![](images/enabletft.png)

After that you can exit and save using **ctrl + x** and hit **Y** to accept to write the file and power off your device using the command

```
sudo shutdown -h now 
```

Once the device is fully powered off, you can now insert the Giant Board into the TFT FeatherWing and re-power the device. You should see the login screen after a short while if everything is setup correctly. It should look something like this

![](images/IMG_20190221_180015730-665x1024.jpg)

---
Enable I2C0 on SDA and SCL pins
---

To enable I2C0 we need to edit **`/boot/uboot/uEnv.txt`** to include the **`GB-I2C0.dtbo`** overlay. This will enable the SDA and SCL labeled pins. Your **uEnv.txt** should look something like the example image below. Once added, save and exit the editor, and reboot your Giant Board. Once rebooted you should see the new interface in **/dev/i2c0**. You can now use it via CircuitPython.

![](images/i2c0-1.png)

---
Enable SPI on MISO, MOSI, and SCK pins
---

Enabling SPI can very a little depending on what you would like to achieve. For most cases enabling SPI with no CS pin set in the overlay will allow you to use it in CircuitPython. In that case you just want to enable SPI in the **uEnv.txt** using **GB-SPI0-SPIDEV-NO-CS.dtbo**. In the Adafruit CircuitPython examples some of the pins, like the CS(chip select), will need to be changed depending on the device you're using.

![](images/spidev-no-cs.png)

There are a few different options for using SPI Dev in Linux. You can enable the same **GB-SPI0-SPIDEV-NO-CS.dtbo** if you plan to toggle the CS pin using another method or if you want SPI Dev to have a CS pin, you can use **GB-SPI0-SPIDEV-CS-PWML1.dtbo**.

---
Enable a second UART
---

If you would like to use a UART that is not the main debug UART, the overlay **GB-UART2-FLX4-AD2-AD3.dtbo** will enable a second UART on pin AD2 and AD3. You can enable the second UART by editing the uEnv.txt

Then you can add the line **GB-UART2-FLX4-AD2-AD3.dtbo** to one of the pre-existing slots.

![](images/seconduart.png)

---
Enable ADC
---

To enable the ADC's we need to edit **`/boot/uboot/uEnv.txt`** to include the **`GB-ADC.dtbo`** overlay. . There is some very good documentation availble about using and testing the ADC below.  
[https://www.linux4sam.org/bin/view/Linux4SAM/UsingSAMA5D2ADCDevice](https://www.linux4sam.org/bin/view/Linux4SAM/UsingSAMA5D2ADCDevice)

Then you can add the line ****GB-ADC.dtbo**** to one of the pre-existing slots.

![](images/adc.png)


---
Enable PWM
---

The Giant Board has 4 PWM's, 3 of which are independent of each other. PWM1, PWM2, and PWM3 are all independent channels. There is one PWM pin labeled as PWML1, which is apart of the same controller as PWM1 but outputs the mirrored signal of PWM1. PWM1 and PWML1 can be used independently as long as both pins are not set as PWM outputs. We have overlays setup to enable single PWM's as well as all of the independent PWM's.

The included file names are:  
**`GB-PWM1.dtbo`**  
**`GB-PWM2.dtbo`**  
**`GB-PWM1-3.dtbo` - Enables PWM1-PWM3**

To enable a PWM1 we need to edit **`/boot/uboot/uEnv.txt`** to include the **`GB-PWM1.dtbo`** overlay. This will enable the PWM1 labeled pin. Once added, save and exit the editor, and reboot your Giant Board.

Once rebooted you should see the new interface by typing the command below.

```
ls /sys/class/pwm/
```

You should now see `**pwmchip0**`

As a simple test, you can use Adafruits example code below with an LED attached to the PWM1 pin and GND

```
import time
import board
import pulseio
 
led = pulseio.PWMOut(board.PWM1, frequency=5000, duty_cycle=0)
 
while True:
    for i in range(100):
        # PWM LED up and down
        if i < 50:
            led.duty_cycle = int(i * 2 * 65535 / 100)  # Up
        else:
            led.duty_cycle = 65535 - int((i - 50) * 2 * 65535 / 100)  # Down
        time.sleep(0.01)
```