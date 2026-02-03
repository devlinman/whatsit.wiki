# Signing commits with ssh keys
## Generate keys
`ssh-keygen -t ed25519 -f ~/.ssh/github-signing.key -C "dev.linman.tech@gmail.com"`

## Add keys to ssh

`eval "$(ssh-agent -s)"`

`ssh-add ~/.ssh/github-signing.key`

+ verify whether the keys are added

`ssh-add -l` (Only SHA256 digest)

`ssh-add -L` (Full public keys)


## configure git to use ssh keys

+ verify email

`git config --get user.email`



```
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/github-signing.key.pub
git config --global commit.gpgsign true
```
+ Sign tags automatically (optional).

`git config --global tag.gpgsign true`

`mkdir -p ~/.config/git`

``` 
echo "dev.linman.tech@gmail.com $(cat ~/.ssh/github-signing.key.pub)" \
> ~/.config/git/allowed_signers
```

`git config --global gpg.ssh.allowedSignersFile ~/.config/git/allowed_signers`


## Make an ssh daemon
+ Optional:
`mkdir -p ~/.config/autostart`

`touch ~/.config/autostart/ssh-add.sh` 
+ put this inside
```
#!/bin/bash
ssh-add ~/.ssh/github-signing.key
```


`chmod +x ~/.config/autostart/ssh-add.sh`

+ Enable ssh daemon

`systemctl --user enable --now ssh-agent.service`

+ Create Socket

Put this in .zshrc or .bashrc

`export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/ssh-agent.socket"`
 
`vim ~/.config/environment.d/ssh-agent.conf`

Put this inside

`SSH_AUTH_SOCK=/run/user/1000/ssh-agent.socket`

+ verify
```
echo $SSH_AUTH_SOCK
/run/user/1000/ssh-agent.socket
```

## GitHub Desktop configuration

+ I am one of those people that use GitHub Desktop, mostly for the convenience of a GUI.

(Yes, there is a reason they made GUIs. Even if everything can be done in CLI)

+ Anyway, I do this for making GitHub Desktop detect my keys.

`SSH_AUTH_SOCK=/run/user/1000/ssh-agent.socket`

+ Add that line to the environment variables section in the desktop file (Can be done in KDE by editing Application) 
+ The desktop file has a line like this:

`Exec=env SSH_AUTH_SOCK=/run/user/1000/ssh-agent.socket /usr/bin/github-desktop %U`

`update-desktop-database ~/.local/share/applications`

`pkill github-desktop`

+ verify

`ls -l $XDG_RUNTIME_DIR/ssh-agent.socket`


## Add keys to GitHub account
+ Copy the public key:

`cat ~/.ssh/github-signing.key.pub`

+ GitHub → Settings → SSH and GPG Keys → New SSH Key (Signing Key)

## Signing

`git commit -S -m "test signed commit"`

+ verify 

`git log --show-signature`

Should show: Good Git Signature....