<h1>SSH Key Utilization</h1>

<h2>Goal</h2>

<b>Making ssh keys for my main Windows PC and sharing the public key with the Ubuntu Server then disabling password login for SSH. Therefore only those with the key (in this case literally just my PC) can SSH into the server and the attack surface of a password login is completely gone.</b>

<h2>Key Generation on Main Windows PC (Powershell)</h2>

```powershell
ssh-keygen -t ed25519 -C "windows-pc"
```

We select the default path and enter our passphrase. Then it will generate the private (/.ssh/id_ed25519) and public key (/.ssh/id_ed25519.pub). 

<h2>Public Key to the MacBook</h2>

We will do this by using Secure Copy Protocol (SCP) to transfer our .pub key to the server through an encrypted channel. SCP follows the syntax of scp [options] [source_path] [destination_path] .

```powershell
scp $env:USERPROFILE\.ssh\id_ed25519.pub don@192.168.86.40:~/pc_key.pub
```
<img width="1397" height="70" alt="image" src="https://github.com/user-attachments/assets/925cbbb6-00a4-4bb6-9502-9c13afb1a5b4" />


We essentially sent to public key in our windows file path to the /home/don directory in linux. 

<h2>Adjusting Public Key on Server</h2>

Once we ssh into the server we need to move arround the public key file for it to work as it's simply in our home directory as of now.

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cat ~/pc_key.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
rm ~/pc_key.pub
exit
```

<h2>Key Test</h2>

When we ssh into the server it shouldn't ask us for the ssh/sudo password but instead the passphrase for the key. This is because our device is trusted with the server but now it's on our device to make sure the person physically on it is safe. 

<img width="780" height="66" alt="image" src="https://github.com/user-attachments/assets/f72ab715-f8b5-46fc-b1c5-aae953d3e049" />

We enter our passphrase and it works!

<h2>Disable Password Login</h2>

Now that we are sure our key works we can disable password login. To do that we will change the /etc/ssh/sshd_config file and set PasswordAuthentication no

```bash
sudo nano /etc/ssh/sshd_config
```

<img width="827" height="77" alt="image" src="https://github.com/user-attachments/assets/99db9218-dfff-49ea-ab6c-1475211caa8b" />

We also check /etc/ssh/sshd_config.d/50-cloud-init.conf and change it to no.

<img width="1032" height="42" alt="image" src="https://github.com/user-attachments/assets/46441b74-d978-457e-87be-bec85cd2c6da" />

Then we restart ssh.

```
sudo systemctl restart ssh
```

Now let's run a command with a grep pipe to check if the server's settings are what we want. 

```
sudo sshd -T | grep -Ei 'passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication'
```

<img width="1400" height="85" alt="image" src="https://github.com/user-attachments/assets/a530f22a-17fa-454f-bb6d-8e24b0a09bc7" />

Our output is perfect!

We will give ssh a try while forcing it to try a password using the "-o PubkeyAuthentication=no" option.

```powershell
ssh -o PubkeyAuthentication=no youruser@server_ip
```

<img width="810" height="42" alt="image" src="https://github.com/user-attachments/assets/566dbf3d-6175-45cd-b947-88f2d8b43c4c" />



