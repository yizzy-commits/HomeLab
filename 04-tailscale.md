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

<h2></h2>
