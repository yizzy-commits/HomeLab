# HomeLab
Learning IT in a productive way with home hardware

Hardware: MacBook Pro 9,1

OS: Ubuntu Server

Network Topology: Spectrum Modem → Google primary puck (NAT) (172.118.x.x → 192.168.86.0/24) → Bridged puck → Server 192.168.86.40

<h2>To-Do</h2>

- check if your double NATed

- check the IP of the bridged puck the mac is connected to

- get tailscale running

- web server for family 

- Use a reverse proxy later. Tools like Caddy, Nginx Proxy Manager or Traefik own ports 80 and 443 and route requests by hostname, so pihole.home and blog.home can both be served on the standard port. It's more to learn, but it's how many homelabs end up.
