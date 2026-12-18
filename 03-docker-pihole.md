# Starting Docker & Pi-hole

<h2>Installing Docker</h2>

We are going to be using docker to hold our Pi-hole containter. So we will install docker and docker compose with the below commands.

```
sudo apt install docker.io docker-compose-v2
```

We'll test docker with a tiny test container via this command.

```
sudo docker run hello-world
```

<img width="1007" height="232" alt="image" src="https://github.com/user-attachments/assets/f98ef8ed-d891-407f-a8e7-6794f7a2b072" />

Awesome!

<h2>Free Port 53 for PiHole</h2>

<b>The problem:</b> Pi-hole is a DNS server, and DNS servers listen on port 53. Ubuntu Server ships with systemd-resolved, which runs a small local DNS cache (the "stub listener") on 127.0.0.53:53. Docker's port mapping 53:53 asks the host to listen on port 53 on all addresses, which overlaps with that loopback address. Only one process can bind a given address and port, so the container fails to start with "address already in use".

<b>The fix:</b> I disabled only the stub listener with a drop-in override rather than editing the main config or disabling the service:

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
printf "[Resolve]\nDNSStubListener=no\n" | sudo tee /etc/systemd/resolved.conf.d/no-stub.conf
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```

The resolv.conf symlink matters because it normally points at the stub listener I just turned off. Repointing it sends the server's own lookups straight to the upstream DNS servers from my router.

<b>Why this approach:</b> Pi-hole's own documentation recommends it. Drop-in files in resolved.conf.d/ are the supported way to override systemd-resolved settings and survive package updates. It's also reversible: delete the file, restore the symlink and restart the service.

<b>Alternative I considered:</b> binding the container to the server's LAN IP only (192.168.86.40:53:53), which avoids touching the OS but ties the compose file to a fixed address.


Now we can test if docker containers can still resolve hosts with this command:


```bash
sudo docker run --rm busybox nslookup google.com
```

--rm deletes the container when it exits, so it leaves nothing behind.

<img width="805" height="272" alt="image" src="https://github.com/user-attachments/assets/c94049bd-b83b-4329-8fc1-fe5c3d060e33" />

Great!

And we can test that our host OS can resolve hosts with nslookup: 

```bash
nslookup google.com
```

<img width="451" height="435" alt="image" src="https://github.com/user-attachments/assets/9bd2a486-474a-429f-93a1-dd87b702f130" />


Great!

<h2>Create and start Pi-hole</h2>

We are going to first create a directory for pihole and enter it.

```bash
mkdir ~/pihole && cd ~/pihole
```

Next we create a compose yaml file in the right inside the directory

```bash
nano compose.yaml
```

Once in nano we copy and paste the PiHole docker compose quick start example with changes to fit our setup. 

https://github.com/pi-hole/docker-pi-hole/#running-pi-hole-docker

```yaml
services:
  pihole:
    image: pihole/pihole:latest   # the blueprint to download
    container_name: pihole
    ports:                        # "server port:container port"
      - "53:53/tcp"               # DNS, larger replies
      - "53:53/udp"               # DNS, most queries
      - "80:80/tcp"               # web dashboard
    environment:                  # settings passed into the container
      TZ: "America/Los_Angeles"   # correct times in logs
      FTLCONF_webserver_api_password: "change-me"
      FTLCONF_dns_listeningMode: "all"   # accept queries arriving via Docker's network
    volumes:
      - ./etc-pihole:/etc/pihole  # keeps your data outside the container
    restart: unless-stopped       # comes back after reboots or crashes
```

Next we tell docker to use the compose file to setup the container along with a test to see if it's up. 

```
sudo docker compose up -d
sudo docker compose ps
```

up creates and starts what the file describes, -d runs it in the background, and ps confirms it's running

<img width="1250" height="597" alt="image" src="https://github.com/user-attachments/assets/c5b4c056-fc40-4a24-9605-b73e2e91cbff" />

Now Pi-hole is running a web interface that we can access through any device on our private network by typing the server's IP Address in the browser. Then we are presented with a login screen.

<img width="667" height="872" alt="image" src="https://github.com/user-attachments/assets/dd772ef5-418c-4560-a569-1da11447a5fd" />

<img width="1257" height="402" alt="image" src="https://github.com/user-attachments/assets/38ea83f9-40c4-43d4-a573-4bf2493617f3" />

Before making DNS for the entire home network run through the server I want to test it on my own device. So I edit my main PC's DNS to be the server. Then I can make the necessary changes to run it network wide. 

<img width="485" height="557" alt="image" src="https://github.com/user-attachments/assets/9e2f40f6-a3aa-4918-94e9-ff15c297531b" />

