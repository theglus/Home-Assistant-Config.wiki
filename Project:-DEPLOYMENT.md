![](https://giphy.com/gifs/cravetvcanada-letterkenny-9A3sZkXTA1IuADrOZo)

# `dev` for Pre-production
## GitHub
- Create `dev` branch from master
## Local
### Checkout `dev` from origin
`git fetch`

`git checkout dev`
### Setup `HostName` alias
```
Host ha
    HostName 000.000.000.00
    User root
    Port 00000

Host rootha
    HostName 000.000.000.00
    User root
    Port 0000
```
### Automate using `pushpull`
```
git config alias.pushpull '!git push && ssh <rootha> "cd /config && git checkout dev && git pull"'
```