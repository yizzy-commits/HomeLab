# Personal Webpage

<h2>Goals</h2>

<b>

1. Create my own Flask app with SQLite using Python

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
