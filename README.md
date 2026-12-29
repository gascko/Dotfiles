# Installation

> [!NOTE]
> Setup installed with [Debian Netinstaller](https://www.debian.org/CD/netinst/)

## Sudo and Git

> [!NOTE]
> Login as root

```
apt install sudo git
```
```
usermod -aG sudo <USERNAME>
```
```
reboot
```

## Dotfiles

> [!NOTE]
> Login as user

```
git clone <REPOSITORY> ~/Dotfiles
```
```
cp ~/Dotfiles/.* ~/
```

## Packages

```
xargs sudo apt -y install < ~/Dotfiles/packages
```
```
sudo reboot
```

## Network

> Remove Wifi from /etc/network/interfaces

> Remove dhcpcd package `sudo apt remove dhcpcd-base`

```
managed=true
```

## Neovim (Editor)

```
cp -r ~/Dotfiles/nvim/ ~/.config/
```

```
git clone https://github.com/neovim/neovim ~/.config/nvim/
```

```
make CMAKE_BUILD_TYPE=RelWithDebInfo
sudo make install
```

## Dwl (Window Manager)

```
git clone --branch 0.7 https://codeberg.org/dwl/dwl.git ~/.config/dwl/
```

```
cp -r ~/Dotfiles/dwl/* ~/.config/
```

```
sudo make install
```

> The `gaps` patch is already applied

## Mew (Searchbar)

```
git clone https://codeberg.org/sewn/mew.git ~/.config/mew
```

```
cp -r ~/Dotfiles/mew/* ~/.config/mew/
```

```
make
```

```
sudo make install
```

## Wlock (Screenlock)

```
git clone https://codeberg.org/sewn/wlock.git ~/.config/wlock
```

```
make
```

```
sudo make install
```

## Mako (Notifications)

```
cp -r ~/Dotfiles/mako/ ~/.config/
```

## Foot (Terminal)

```
cp -r ~/Dotfiles/foot/ ~/.config/
```

## Grub

```
set GRUB_TIMEOUT=0
```

> /etc/default/grub

```
sudo update-grub2
```

### Cron 

**Battery Warning**

```
DBUS_SESSION_BUS_ADDRESS="unix:path=/run/user/1000/bus"
* * * * * /home/<USERNAME>/.config/dwl/scripts/checkBattery.sh
```

> `crontab -e`

### Printing

```
sudo adduser <USERNAME> lpadmin 
```

> CUPS GUI at `http://localhost:631/admin`

## Swayimg (Image Viewing)

```
cp -r ~/Dotfiles/swayimg/ ~/.config/
```
