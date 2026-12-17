# Starting Docker & PiHole

<h2>Installing Docker</h2>

We are going to be using docker to hold our PiHole containter. So we will install docker and docker compose with the below commands.

```
sudo apt install docker.io docker-compose-v2
```

We'll test docker with a tiny test container via this command.

```
sudo docker run hello-world
```

<h2>Free Port 53 for PiHole</h2>

