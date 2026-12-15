<h1>Hardware</h1>

<h2>MacBookPro9,1 (Mid 2012)</h2>

<b> Processor:</b> Quad-core Intel Core i7 (2.3 GHz Ivy Bridge)

<b>Display:</b> 15.4-inch (1440 x 900 standard resolution)

<b>Memory & Storage:</b> 8 GB DDR3 RAM and 500 GB HDD 

<b>Graphics:</b> Intel HD Graphics 4000 integrated graphics

</b>Ports:</b> 2x USB 3.0, Thunderbolt, FireWire 800, Ethernet (RJ-45), SDXC card slot, and headphone jack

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

Going back to me skipping the network setup portion...it kinda backfired once I eventually plugged into one of our Google WiFi pucks and didn't get an IP address. The issue was that there was no DHCP config. 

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
