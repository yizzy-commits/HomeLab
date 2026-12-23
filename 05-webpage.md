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

<h2>Pulling code from Server</h2>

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
