# Tailscale
https://tailscale.com/docs

<h2>Goal</h2>

Access my server from anywhere without port forwarding, so nothing on my home network is exposed to the internet. I'll do this by joining the server and my other devices to a Tailscale tailnet, so only devices signed into my account can connect over the internet.

<h2>Tailscale Explanation</h2>

It's worth explaining what exactly Tailscale does and not just why we are using it. Every device in the tailnet is an equal peer (a "node") that connects directly to the others over WireGuard tunnels. The only central piece is Tailscale's coordination service, which acts like a phone book and key exchange. It tells your devices who exists and how to find each other, and your actual traffic doesn't flow through it. The server joins as a peer, and your PC, phone, and anything else join as peers too.

<h2>Installation</h2>

First, we start by running the install command that Tailscale documentation gives for Linux.

```
curl -fsSL https://tailscale.com/install.sh | sh
```

Then it'll tell us "Installation complete! Log in to start using Tailscale by running: sudo tailscale up"

<h2>Joining the Tailnet</h2>

We then run the command tailscale told us to which gives a link to join the device to the tailnet.

```
sudo tailscale up
```

<img width="677" height="157" alt="image" src="https://github.com/user-attachments/assets/2b23b231-22fe-4a40-a555-92ea3850ce8a" />

I made the mistake of not creating a Tailscale account before this as the server is trying to join a tailnet, not make one. This goes back to how we need to switch our thinking from being server-central to app-central. Unlike our Pi-hole project before we aren't setting up the server as the central piece. Our server is simply a peer in Tailscale which we can talk to.

When we go to the link we will be prompted to sign in. Once we sign in the device will be joined to the tailnet. 

<img width="1972" height="737" alt="image" src="https://github.com/user-attachments/assets/b32b4a1f-6b29-47ff-afab-9ad0c2246c4f" />


<h2>Opting out of MagicDNS</h2>

Tailscale uses what they call, "MagicDNS", which essentially becomes the DNS server that all your nodes look to for easy name access.  It lets you to use a machine’s name instead of its IP address. 

Setting up Tailscale altered the override file we made in the Pi-hole project

<img width="807" height="181" alt="image" src="https://github.com/user-attachments/assets/cdd27a52-a3bf-453c-a459-abe705b2aecd" />

This isn't a total disaster since we can still resolve hosts it's just that our DNS is going through Tailscale now which we don't really want or need. It's more useful on the devices you connect from and the server doesn't fall in that category.

So we do this command to turn it off:

```
sudo tailscale set --accept-dns=false
```

Now we check the /etc/resolv.conf file which was changed

```
ls -l /etc/resolv.conf
```

<img width="1101" height="47" alt="image" src="https://github.com/user-attachments/assets/86b61679-34eb-47f7-98a7-d4ef968dfa4f" />

We see it comes back as "/etc/resolv.conf -> /run/systemd/resolve/resolv.conf" so our Tailscale command worked. We have our symlink back. 

<img width="955" height="437" alt="image" src="https://github.com/user-attachments/assets/3908211e-4eaa-49ac-b60e-295071925cee" />

Our DNS is simply pointing to our router again. Tailscale DNS is out of the mix and we're back the Pi-hole project setup. 

<h2>Test from outside the LAN</h2>

Now with Tailscale downloaded on my phone and configured as a VPN I can visit the Tailscale IP of the server. This means I can enter the Pi-hole web interface from outside the local network!

<img width="482" height="937" alt="image" src="https://github.com/user-attachments/assets/19fa647c-22a2-4884-9e06-8ea56d62c4d2" />
