# Personal Webpage

<h2>Goals</h2>

<b>

1. Create and host my own Flask app with SQLite using Python

- Main PC (write code) → GitHub (stores it) → Server (downloads and runs it)


2. Set up the Caddy reverse proxy along with Pi-hole to get webpage address names (ex.blog.home.arpa)


3. Set up outside access with Tailscale

</b>

<h2>Flask App</h2>

<h3>Check the tools</h3>

We can run these simple commands to check python and git on our PC

```
py --version
git --version
```

<h3>Make the app and run it</h3>

We will be working the VS Code. On VS code we will enter the website folder and the app.py file which is where our code will go.

<img width="572" height="106" alt="image" src="https://github.com/user-attachments/assets/23de5c37-bc77-4b11-9306-c10d53147d8f" />

Now we run these two commands in our VS Code terminal: 

```
py -m venv .venv
.venv\Scripts\python -m pip install flask
```

The first line makes a private toolbox for this project (the virtual environment). The second puts Flask in that toolbox.

In our app.py file we can get to putting some basic python.

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from my homelab!"
```

In order: get Flask, create your app, and when someone visits the home page (/), send back that text. The indented line matters, since Python uses indentation to know what belongs inside home

We make sure to save the python file and the run it in the terminal:

```
.venv\Scripts\python -m flask --app app run --debug
```

<img width="885" height="1335" alt="image" src="https://github.com/user-attachments/assets/ed1f0524-3f6c-4589-8500-2a851710fc24" />

So that was our debug server running our code

<h2>Save snapshot to git</h2>

In VS Code, create a file named .gitignore separate from the gitignore inside the .venv folder containing:

```
.venv/
__pycache__/
```

It tells Git what not to save: your toolbox and Python's temporary files.

<img width="302" height="311" alt="image" src="https://github.com/user-attachments/assets/d68d5522-4fcf-4948-b804-d91fc85663ab" />

(We get to requirements.txt next...)

Then click + in the terminal panel for a second terminal, and run:


```
.venv\Scripts\python -m pip freeze > requirements.txt
git init -b main
git add .
git status
```

1. Writes your package list, so the server can rebuild the toolbox.
2. Starts tracking this folder, on a branch named main.
3. Picks everything (except ignored files) for the next snapshot.
4. Shows what got picked. It changes nothing.

<img width="436" height="117" alt="image" src="https://github.com/user-attachments/assets/ba1da5fa-e93b-4b9b-bb4a-e7ba24a87e08" />

Now the snapshot:

```
git commit -m "First Flask app"
git log --oneline
```

commit saves everything added as one snapshot, and -m attaches a note saying what it was. git log --oneline lists snapshots, one per line. We see one, with a short code in front of it which is our first save point.

<img width="372" height="42" alt="image" src="https://github.com/user-attachments/assets/c6a4c869-da7c-42da-8f68-90a8f18dcbe7" />

On github.com, click + (top right) > New repository. Name it website, pick Private, and don't add a README, .gitignore or license. You want it empty, so its history doesn't clash with yours.

Next we'll send it to GitHub:

```
git remote add origin https://github.com/YOUR-USERNAME/website.git
git push -u origin main
```

remote add origin saves the repo's address under the nickname origin. push uploads the main branch there. -u remembers the pairing, so next time we can type just git push.

<img width="822" height="392" alt="image" src="https://github.com/user-attachments/assets/1fb34627-5694-4ae9-93c3-9ef26fbb5cb4" />

<h3>Pulling code from Server</h3>

First, we ssh into our server as we are used to. 

Then on the server:

```
git --version
ssh-keygen -t ed25519 -C "homelab-server"
cat ~/.ssh/id_ed25519.pub
```

1. Checks Git is installed. If it isn't: sudo apt install git.

2. Makes a key pair for the server. Set the location and passphrase

3. Prints the public key

On GitHub we open the private website repo, then Settings > Deploy keys > Add deploy key. Paste the public key and leave "Allow write access" unchecked.

A deploy key opens only this one repo, and read-only means the server can download but never change your code.

Back on the server since we can now pull from the private repo with the key pair:

```
git clone git@github.com:yizzy-commits/website.git ~/website
ls ~/website
```

<img width="387" height="47" alt="image" src="https://github.com/user-attachments/assets/34e667e9-7c38-4ea6-b034-9f7c7b0d5044" />

As shown in the screenshot we have our python code and requiremnets text!

<h3>Deploying code</h3>

With our code now on the server we will begin the process of hosting it. 

First we download the python3 virtual enviornment:

```
sudo apt install python3-venv
```

Then we move into the website directory and set up the virtual environment:

```
cd ~/website
python3 -m venv .venv
```

Now we install the requirements and Gunicorn. Gunicorn is a lightweight, production-ready Python HTTP server—primarily a WSGI server that also supports ASGI—used to run Python web applications.

```
.venv/bin/python -m pip install -r requirements.txt gunicorn
```

<img width="1242" height="47" alt="image" src="https://github.com/user-attachments/assets/1c298142-3fd7-4df3-a6d9-af573370f3fc" />

Now we use Gunicorn to start the app:

```
.venv/bin/gunicorn --bind 127.0.0.1:8000 app:app
```

app:app means "in app.py, use the object named app". 127.0.0.1 keeps it reachable only from the server itself.

<img width="1171" height="132" alt="image" src="https://github.com/user-attachments/assets/b23e7017-4d7b-45b5-a88b-19f42ef0c658" />

When we test it by running: 

```
curl http://127.0.0.1:8000
```

<img width="545" height="42" alt="image" src="https://github.com/user-attachments/assets/65db983f-d8d7-4af1-af67-703b1e0f0744" />

We get a response!

<h3>Systemd to Gunicorn</h3>h3>

We know that our server can run the website but we want it to run in the background constantly and not take up a terminal. So we are going to make a system daemon file and give it instructions on handling Gunicorn. 


```
sudo nano /etc/systemd/system/website.service
```

In nano we enter:

```
[Unit]
Description=My Flask website
After=network.target

[Service]
User=don
WorkingDirectory=/home/don/website
ExecStart=/home/don/website/.venv/bin/gunicorn --bind 127.0.0.1:8000 app:app
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

- [Unit] describes it and says to start after basic networking is set up.
- User=don runs it as you, not root, so a bug in your app can do less damage.
- WorkingDirectory and ExecStart say where to go and what to run.
- Restart=on-failure brings it back if it crashes.
- WantedBy is what lets it start at boot.

Save with Ctrl+O, Enter, then exit with Ctrl+X. Now we get the daemon running:

```
sudo systemctl daemon-reload
sudo systemctl enable --now website
systemctl status website
```

<img width="1256" height="422" alt="image" src="https://github.com/user-attachments/assets/c4b445e6-c274-4921-8c6c-f1c6ae21643b" />

<h2>Reverse Proxy</h2>

<h3>Taking Pi-hole off port 80</h3>

We need to edit the Pi-hole compose file and we'll make a backup before we edit:

```
cd ~/pihole
cp compose.yaml compose.yaml.bak
nano compose.yaml
```

Once inside the yaml file we change 80:80 to be 8080:80. The left number is the port on the server, and the right is the port inside the container.

<img width="220" height="90" alt="image" src="https://github.com/user-attachments/assets/2d7aa80c-6b83-40e1-bcbd-42782e78b989" />

<h3>Caddy</h3>

We install Caddy with Ubuntu's own package:

```
sudo apt update && sudo apt install caddy
```

Enter the Caddy config:

```
sudo nano /etc/caddy/Caddyfile
```

Replace everything in the file with:

```
http://liams.home.arpa {
    reverse_proxy 127.0.0.1:8000
}
```

When a request asks for liams.home.arpa, it'll pass it to Gunicorn on port 8000.

We confirm and test the Caddy configuration:

```
caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
curl -H "Host: liams.home.arpa" http://127.0.0.1
```

1. Checks the file for mistakes before you use it.
2. Applies the new config without fully restarting Caddy.
3. Tests it before DNS exists. -H tells Caddy "I'm asking for this name" while connecting to the server itself.

<img width="1246" height="300" alt="image" src="https://github.com/user-attachments/assets/52346aac-3244-4a1d-9165-a3b89a2a3abe" />

<h3>DNS record in Pi-hole</h3>

Why do we need Pi-hole again? Well remember that we are getting DNS resolution through Pi-hole so we can utilize this control to link a name to an IP. liams.home.arpa doesn't exist on the internet, so outside DNS wouldn't know where to send you if you entered that name. But our Pi-hole can act as the guide to our server's IP. THEN Caddy takes over once the connection reaches the server to direct the request to the correct port based on the name in the file we just made. If this is confusing you're not alone! But think about Pi-hole as sending you to an apartment building and then Caddy sends you to the specific apartment. 

Now let's make the record in Pi-hole by going to Settings then to Local DNS Records.

<img width="932" height="580" alt="image" src="https://github.com/user-attachments/assets/63a9a6bc-6a30-441e-93ba-c8f76f5c2f9e" />

I enter the URL and moment of truth...

<img width="1277" height="211" alt="image" src="https://github.com/user-attachments/assets/fbd8a3ac-d220-4312-8f7b-060633807909" />


