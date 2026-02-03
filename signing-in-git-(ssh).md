# Signing commits with SSH keys

This is an educational guide that shows how to sign Git commits using **SSH keys** instead of GPG.

SSH key signing is supported by GitHub Desktop.

---

## Generate keys

```
ssh-keygen -t ed25519 -f ~/.ssh/github-signing.key -C "dev.linman.tech@gmail.com"
```

---

## Add keys to ssh-agent

Start agent:

```
eval "$(ssh-agent -s)"
```

Add Private key:

```
ssh-add ~/.ssh/github-signing.key
```

Verify:

```
ssh-add -l   # Only SHA256 digest
ssh-add -L   # Full public keys
```

---

## Configure Git to use SSH signing

Verify email:

```
git config --get user.email
```

Enable SSH signing:

```
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/github-signing.key.pub
git config --global commit.gpgsign true
```

(Optional) Sign tags automatically:

```bash
git config --global tag.gpgsign true
```

---

To verify all config keys:

```
git config --global --list | grep -E "sign|gpg"
```


## Configure allowed signers file

Create config directory:

```
mkdir -p ~/.config/git
```

Write allowed signers file:

```
echo "dev.linman.tech@gmail.com $(cat ~/.ssh/github-signing.key.pub)" > ~/.config/git/allowed_signers
```

Tell Git to use it:

```
git config --global gpg.ssh.allowedSignersFile ~/.config/git/allowed_signers
```

---

## Enable ssh-agent daemon

Enable agent service:

```
systemctl --user enable --now ssh-agent.service
```

---

## Set SSH_AUTH_SOCK permanently

Add socket to your shell in `.zshrc` or `.bashrc`:

```
export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/ssh-agent.socket"
```

To make it persistent:

```
mkdir -p ~/.config/environment.d
```

```
echo "SSH_AUTH_SOCK=/run/user/1000/ssh-agent.socket" >  ~/.config/environment.d/ssh-agent.conf
```


Verify:

```
echo $SSH_AUTH_SOCK
```

Should output:

```
/run/user/1000/ssh-agent.socket
```

---

## Autostart Script (Optional)

### script

```
mkdir -p ~/.local/bin
vim ~/.local/bin/ssh-add-sign.sh
```

Put inside:

```
#!/usr/bin/env bash
ssh-add ~/.ssh/github-signing.key
```

Make executable:

```
chmod +x ~/.local/bin/ssh-add-sign.sh
```

---

+ You may need to create KDE autostart desktop entry to start the script.

---

## GitHub Desktop configuration


+ I am one of those people that use GitHub Desktop, mostly for the convenience of a GUI.

(Yes, there is a reason they made GUIs. Even if everything can be done in CLI)

+ Anyway, I do this for making GitHub Desktop detect my keys.

Pass this as an environment variable to GitHub Desktop:
```
SSH_AUTH_SOCK=/run/user/1000/ssh-agent.socket
```
It can be done easier in KDE using application editor, but essentially: 

Edit the desktop entry:

```
Exec=env SSH_AUTH_SOCK=/run/user/1000/ssh-agent.socket /usr/bin/github-desktop %U
```

Update desktop database:

```
update-desktop-database ~/.local/share/applications
```

Restart GitHub Desktop:

```
pkill github-desktop
```

Verify socket exists:

```
ls -l $XDG_RUNTIME_DIR/ssh-agent.socket
```

---

## Add signing key to GitHub

Copy public key:

```
cat ~/.ssh/github-signing.key.pub
```

Then:

GitHub → Settings → SSH and GPG Keys → New SSH Key (**Signing Key**)

---

## Signing commits

Create signed commit:

```
git commit -S -m "test signed commit"
```

Verify:

```
git log --show-signature
```

Should show:

```
Good "git" signature...
```

---



