<h1>Goal</h1>

<b>Get my MacBook Pro running Ubuntu Server OS and operating like a server.</b> 

<h1>Hardware</h1>

<h2>MacBookPro9,1 (Mid 2012)</h2>

<b> Processor:</b> Quad-core Intel Core i7 (2.3 GHz Ivy Bridge)

<b>Display:</b> 15.4-inch (1440 x 900 standard resolution)

<b>Memory & Storage:</b> 8 GB DDR3 RAM and 500 GB HDD 

<b>Graphics:</b> Intel HD Graphics 4000 integrated graphics

<b>Ports:</b> 2x USB 3.0, Thunderbolt, FireWire 800, Ethernet (RJ-45), SDXC card slot, and headphone jack

<h2>Network Equipment</h2>

Spectrum ISP modem/router

Google Wifi AC1200 dual-band (2.4 GHz and 5 GHz) Wi-Fi 5 (802.11ac) mesh router system

3 Google WiFi Pucks

Cat8 ethernet cable

<h1>OS</h1>

<b>Ubuntu Server:</b> Ubuntu 26.04.1 LTS

<h1>Inital Setup</h1>

<h2>Installing Ubuntu Server</h2>

I flashed my USB stick with Ubuntu Server on my main PC and then plugged it into the Mac. The setup process was very easy. The main things that I had to give some thought to were the password, network config, and OpenSSH. When it came to the password I was divided because I wanted security but also didn't want to go insane every time I had to enter a sudo command. After some thought I came up with a moderately complex password. At the time of setup I was not plugged in via ethernet and the Wi-Fi card drivers didn't register so I just skipped the network portion of setup. The final screen offered the download OpenSSH which I did to make a seamless transition to remote administration from my main PC.

<h2>Getting Internet Connection</h2>

Going back to me skipping the network setup portion...it kinda backfired once I eventually plugged into one of our Google WiFi pucks and didn't get an IP address when I checked with >ip a. The issue was that there was no DHCP config. 

I had to alter the netplan yaml file and did that with nano. 

```bash
sudo nano /etc/netplan/*.yaml
```

I then altered the netplan yaml file to be as shown...

```yaml
network:
  ethernets:
    enp2s0f0:
      dhcp4: true
      match:
        macaddress: a8:20:66:2b:4e:1a
      set-name: enp2s0f0
  version: 2
```

The key was adding that dhcp4 line so that the server would request an IP from the dhcp server. 

Next we save our changes with the netplan apply command then check the results with ip a.

```bash
sudo netplan apply
ip a
```

<img width="1197" height="327" alt="image" src="https://github.com/user-attachments/assets/4a6078f2-f5c8-46c6-9d88-a3ece1a482da" />

Now that I had connection to the internet I downloaded the net-tools package.

<h2>DHCP Reservation</h2>
Now that my server had gotten an IP address from the router I could reach the internet but it was like any other device on the network with an IP that would be rotated. That's a complete no go for our server. We want it to stay put so that everything we configure isn't confused when the server isn't at the address it's supposed to be.

So to do that we go into the Google WiFi app and make a DHCP Reservation. It's very easy. We simply go to Advanced networking > DHCP IP reservations > find the MAC address of the server > enter the 192.168.86.x address we want. We'll set it to the IP address the server already has because why complicate it?

<img width="566" height="165" alt="image" src="https://github.com/user-attachments/assets/08290545-a1dc-40d7-b8a7-9c3065b40691" />

<h2>Reprogramming Lid Shutoff</h2>

It's cool that our IP is steady now but that means nothing if the server is off because we closed the lid of the laptop. Servers serve 24/7! To fix this we will change the systemd config. Specifically the logind.conf.d and we'll make a new file called lid.conf . 

```bash
sudo mkdir -p /etc/systemd/logind.conf.d
sudo nano /etc/systemd/logind.conf.d/lid.conf
```

That second command made the file which we edit with nano.  Once we enter nano we will enter this...

```
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

Then we apply it. 

```
sudo systemctl restart systemd-logind
```

<h2>Cooling</h2>

One potentially critical issue with this Mac is that it get's very hot. After consulting Claude about this it told me there were some packages I could install since Linux doesn't always spin up the fans properly. 

The first was lm-sensors. This doesn't change fan behavior but gives us the ability to check the temperature.

```
sudo apt install lm-sensors
```

The next was mbpfan thermald which will change fan behavior.

```
sudo apt install mbpfan thermald
sudo systemctl enable --now mbpfan thermald
```

Now we can do the >sensors command to get the temp of the internals and the fans should be more active.


<img width="697" height="200" alt="image" src="https://github.com/user-attachments/assets/80d9fa14-fbf3-4a35-a2a3-8097af8fa006" />

<h1>Lessons Learned</h1>

- Have the server joined to the network during OS initial setup so that it's network interface can be configured during that process for a seamless start. 

- Use ">ip a" when you can't use ifconfig/net-tools because it's depreciated.

- /etc/netplan/*.yaml can be altered to change network settings
