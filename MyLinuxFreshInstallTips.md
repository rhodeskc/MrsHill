# How I set up my linux install

A brief introduction.

## A note beforehand

I'm going to assume some things. You should know what all the commands do even if you're not proficient in it:

```sh
cat << EOF > heredoc.txt
I get here
EOF

cat << 'EOF' > heredoc2.txt
I know the difference between this and the previous one
EOF
```

- `touch`, `vi`, `ssh`, `grep`, `awk`, `sed`, `sudo`, `visudo`, `tee`
- `dnf` vs. `flatpak`, `apt` vs. `snap`
- `journalctl`, `systemctl`, `nmcli`

## Steps, in order

These might not be the exact steps you take, but they're the generalized approach, steps and individual commands I tend to use. I've removed some that are specific to the security of my system but left in generalized steps and/or instructions on how to set them yourself.

It's not a be-all and end-all for how to set up a system; I change it every time I'm going into a new install. But I usually do at least these steps.

- set up wifi
- set up my editor
- set up SSH
- install some of the common tools I use
- Set up github
- Set up VM Hosting stuff
- Configure a faster boot time (sometimes I will also set up autologin until I'm done, then disable it)

### Setting up wifi

- WHAT: WiFi
- WHY: I'm not using a wired connection.
- NEEDED?: Not always. In Kubuntu I had to connect to install; in other distros not.

```sh
SSID="enter the SSID you prefer here"
PWORD="enter the pw for that SSID here"
nmcli radio wifi on
nmcli device wifi rescan
nmcli device wifi list
nmcli device wifi connect "${SSID}" password "${PWORD}"

# Save PW for all users - optional; needed if you want to have wifi connect even if your user is not logged in.
# These settings tend to change a bit from distro to distro
sudo nmcli connection modify "${SSID}" connection.permissions ""
sudo nmcli connection modify "${SSID}" 802-11-wireless-security.psk-flags 0
sudo nmcli connection modify "${SSID}" 802-11-wireless-security.psk "${PWORD}"
```

### Setting my editor

- WHAT: set my editor and preferred defaults. 
- WHY: Don't fight every single edit

```sh
cat << 'EOF' >> ~/.bash_aliases
# Set VI as the default
export VISUAL=vi
export EDITOR="$VISUAL"
EOF
```

- WHAT: set my preferences.
- WHY: Consistency for what happens when I press tab.

```sh
cat << EOF > ~/.vimrc
set expandtab
set tabstop=4
set shiftwidth=4
set softtabstop=4
EOF
```

### Set up SSH

- WHAT: SSH works in two directions - going in, going out.
- WHY: It also manages git credentials for github. Allows me to do things remotely.
- IMPORTANT: this can create a vulnerability if you don't harden it immediately after setting it up. See [SSHole exploit](https://www.google.com/search?q=SSHole) for details.
- REALLY IMPORTANT: If doing remotely, do not stop between enabling firewall and opening the firewall port is open. Do that as one step. If you don't, you're locked out.

```
sudo dnf install -y openssh-server
sudo dnf install -y firewalld
sudo mkdir -p /etc/systemd/system/sshd.service.d
sudo vi /etc/systemd/system/sshd.service.d/override.conf
#[Service]
## Clear any previous ExecStart from the main unit and overrides
#ExecStart=
## Start sshd without using $OPTIONS
#ExecStart=/usr/sbin/sshd -D
sudo systemctl enable sshd
sudo systemctl start sshd
sudo systemctl status sshd

# Open firewall port.
sudo systemctl enable firewalld
sudo systemctl start firewalld
sudo systemctl status firewalld
sudo firewall-cmd --add-service=ssh --permanent
sudo firewall-cmd --reload
sudo ss -tlnp | grep ':22'

# The SSHD info is in /usr/lib/firewalld/services/ssh.xml
# If changing the default port, modifying it there will allow the named service port approach
# instead of using sudo firewall-cmd --permanent --add-port=53317/tcp

# DISABLE ROOT LOGIN ON THIS MACHINE
[[ ! -f "/etc/ssh/sshd_config" ]] && echo "Can't find SSHD config"
echo "PermitRootLogin no" | sudo tee -a /etc/ssh/sshd_config
sudo grep -e "PermitRootLogin" /etc/ssh/sshd_config

# Validate config
sudo sshd -t

# ONLY ALLOW GROUP MEMBERS SSHUSERS TO SSH IN.
sudo groupadd sshusers
sudo usermod -aG sshusers $USER 

# Verify 
groups $USER
# Add to SSH Config
echo "AllowGroups sshusers" | sudo tee -a /etc/ssh/sshd_config
# Validate config
sudo sshd -t

# KICK IDLE CLIENTS
sudo tee -a /etc/ssh/sshd_config <<EOF
ClientAliveInterval 300
ClientAliveCountMax 2
EOF
# Verify
sudo sshd -t

# Other good practice options suggested
# Port 2222 # Don't forget to update firewall.
# PermitRootLogin no
# PasswordAuthentication no
# PubkeyAuthentication yes
# AllowGroups sshusers
# ClientAliveInterval 300
# ClientAliveCountMax 2
# PermitEmptyPasswords no
# X11Forwarding no

sudo systemctl restart sshd
```

### SSH Hardening #2 - fail2ban

- WHAT: Install [fail2ban](https://en.wikipedia.org/wiki/Fail2ban)
- WHY: fail2ban blocks repeated attempts from the same IP to SSH login. Without it, someone can attempt an endless number of times to log in. It's a cheap way to add a little protection to the system.

```
# Install
sudo dnf config-manager --enable rock-x86_64-extra
sudo dnf config-manager --enable rock-updates-x86_64-extra
sudo dnf install fail2ban

# Work on the copy as good practice.
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

# Cursory check that the jail file has settings enabled
sudo grep -n -e "bantime" -e "findtime" -e "maxretry" -e "\[DEFAULT\]" /etc/fail2ban/jail.local| grep -v ":#" | head -8

# Under DEFAULT, if not already there:
# allowipv6 = auto
# Change backend = auto to backend = systemd
sudo grep -n -e "backend =" -e "\[DEFAULT\]" /etc/fail2ban/jail.local | grep -v ":#"

# Update to be:
# [sshd]
# enabled = true
# port    = ssh
# logpath = %(sshd_log)s
# backend = %(sshd_backend)s
sudo grep -n -i "\[sshd\]" /etc/fail2ban/jail.local | grep -v ":#"

sudo systemctl enable fail2ban
sudo systemctl start fail2ban
sudo systemctl status fail2ban
```

### Install some additional system tools

- WHAT: I use these for my laptop. Some don't make sense if not a laptop.
- WHY: They're different system tools that do different things; also not the only version of the various tools. I prefer btop over htop, for example
- TL,DR: 
    - `btop` - like task manager's performance tab
    - `brightnessctl` - I dim my laptop's screen at night. Makes no sense on my remote server.
    - `tmux` - youtube this. Extremely useful.
    - `tree` - good for visualizing directories in konsole
```sh
sudo dnf install -y btop \
                    brightnessctl \
                    tmux \
                    tree

# Python black linting if using Python
sudo dnf install -y python-black.noarch
```

### Remove and rename auto installed tools that not only do I not use, but interfere with the way I work

I always end up launching Discover instead of Discord. So when I renamed it to `z_Discover`.

```sh
sudo dnf remove -y telegram-desktop.x86_6
sudo dnf remove -y plasma6-kmail.x86_64
DISCOVER_LINK=$(find $HOME/.local/ -iname "org.kde.discover.desktop" -type f)
sed -e -i "s/Name=Discover/Name=z_Discover/" $DISCOVER_LINK
```

### Github specific stuff

- WHAT: set up passkeys for github
- WHY: Without this, it's like trying to do things without a password.
- NOTE: You might not need ksshaskpass. I did.
  
```sh
# Install ksshaskpass for handling passwords automatically. This allows using a private
# key with a password in it.

echo ">>>> Installing ksshaskpass to handle saved passwords with the private keys"
sudo dnf install -y ksshaskpass keychain
echo ">>>> Configuring environment."
#mkdir -p .config/environment.d
{
    echo "SSH_ASKPASS=/usr/bin/ksshaskpass"
    echo "SSH_ASKPASS_REQUIRE=prefer"
} >> ~/.config/environment.d/ssh_askpass.conf
cat ~/.config/environment.d/ssh_askpass.conf
echo "<<<< ksshaskpass configuration complete."
```

Create the SSH home directory for your user.

```sh
# --- Create the SSH configuration directory ---
mkdir -p ~/.ssh
chmod 700 ~/.ssh        # Secure directory permissions
```

Generate the keys needed for your "identity"

```sh
# Don't use ed25519 as of December 2026; per NSA key is no longer considered secure without a passkey.
# OLD: ssh-keygen -t ed25519 -C "git@github.com" -f ~/.ssh/id_ed25519_github
# Keygen using ECDSA P-384
sudo ssh-keygen -t ecdsa -b 384 -f ~/.ssh/id_ecdsa384_github

# You'll see prompts:
# Enter file in which to save the key (/home/you/.ssh/id_ecdsa384_github): ~/.ssh/id_ecdsa384_github
# Press Enter to accept the default, or choose a specific name, e.g.:
# ~/.ssh/id_ecdsa384_github

# Enter passphrase (empty for no passphrase): Abby + nick, no space, camel.
# For GitHub, use a passphrase unless you have a good reason not to.
# This protects the private key if your machine is compromised.
# That creates:
# Private key: ~/.ssh/id_ecdsa384_github
# Public key: ~/.ssh/id_ecdsa384_github.pub
cat ~/.ssh/id_ecdsa384_github.pub

### Github side
# 2. Add the key to GitHub
# Go to GitHub
# Click your profile icon → Settings
# Left menu → SSH and GPG keys
# Click New SSH key
# Give it a name (e.g., OpenMandriva Laptop): T14Lappy
# Paste the public key
# Save

### Test
# This might need -k
ssh-add -k ~/.ssh/id_ecdsa384_github
ssh -T git@github.com # "Hi username! You've successfully authenticated, but GitHub does not provide shell access."

# --- Create / edit your authorized_keys file ---
# Paste your public key into this file
{
cat ~/.ssh/id_ecdsa384_github.pub
echo ""
} >> ~/.ssh/authorized_keys
# Verify
cat ~/.ssh/authorized_keys

# --- Create / edit your SSH Config file ---
# This adds it to the top of the file by:
# 1. creating a temporary file
# 2. copying the ssh config contents to that file
# 3. Adding the new stuff via heredoc to the start of the file
# 4. copying the contents of the temporary file to the config file
# In theory shouldn't require the chmod 600 step, but it doesn't hurt to be extra sure.
tmp=$(mktemp "/tmp/ssh_conf.XXXXXXXX")
cat - ~/.ssh/config > "$tmp" << 'EOF'
Host github.com
    ForwardX11 no
    AddKeysToAgent yes
    IdentityFile ~/.ssh/id_ecdsa384_github

EOF
cat "$tmp" > ~/.ssh/config
chmod 600 ~/.ssh/config
rm "$tmp"

# --- Secure the key file ---
chmod 600 ~/.ssh/authorized_keys

# --- Verify everything looks correct for the permissions ---
ls -al ~/.ssh

# --- Test SSH authentication issues (optional) ---
# View security logs for failed logins or key rejections
# sudo tail -f /var/log/secure              # RHEL / CentOS / OpenMandriva
# OR, for systemd-based systems:
journalctl -u sshd -f                     # Follow SSH daemon logs live
```

### Virtualization & SSH Configuration Script

- WHAT: I run virtual machines using virt-manager and qemu.
- WHY: Without these steps, I can't run virtual machines
- TL,DR: Check for the groups. Add the groups, Install services. Enable services. Add myself to the virtualization group.
- WARNING: This operates as super user. You can do real damage here if you "forget" you're super user, like deleting the OS. I do this in a completely separate konsole and then close the konsole.

```sh
# --- Become root (or run commands with sudo) ---
# Use sudo when needed; `sudo su -` gives you a root shell
sudo su -

# --- Check current group memberships ---
groups

echo ">>>> Checking if groups exist. If nothing appears here, they don't."
getent group | grep -E "virt|qemu"
# getent group | grep -i virt
# getent group | grep -i qemu
echo "<<<< End check."

echo ">>>> Installing services needed for virtualization."
sudo dnf install -y \
    virt-manager \
    qemu \
    qemu-kvm \
    qemu-img \
    iptables
sudo systemctl enable --now libvirtd
echo ">>>> Checking if groups exist. If nothing appears here, they don't."
getent group | grep -Ei 'libvirt|kvm|qemu'
echo "<<<< Activate virtualization groups."

# --- Activate virtualization-related groups ---
# Add yourself to libvirt and qemu if not already:
newgrp libvirt
newgrp qemu
sudo usermod -aG libvirt,qemu,kvm cornelius
virt-manager
```

### GRUB: Faster boot

- WHAT: Modified Grub
- WHY: I don't need to wait most of the time. MOST of the time.
- WARNING: this is a relatively safe change, but messing up Grub can prevent the computer from booting.
- RECOVERY: If you ever nuke your grub file, you can use your installer to regenerate it, rather than going through and trying to undo all your effort.

```
# Backup
sudo cp /etc/default/grub /etc/default/grub.bak

# Check
sudo grep GRUB_TIMEOUT /etc/default/grub
# GRUB_TIMEOUT="10"

# Modify - set it to 3 seconds
sudo sed -e "s/GRUB_TIMEOUT=\"10\"/GRUB_TIMEOUT=\"3\"/" /etc/default/grub

# If you see settings that you like, make the permanent change
sudo sed -i -e "s/GRUB_TIMEOUT=\"10\"/GRUB_TIMEOUT=\"3\"/" /etc/default/grub

# Verify
sudo grub2-mkconfig -o /boot/grub2/grub.cfg || return 1

# Changes will now be seen on reboot.
```

### BONUS: Setting up a printer

```sh
# Was installing a Brother DS-740D
sudo rpm -ihv --nodeps brscan5-1.5.1-0.x86_64.rpm
rpm -qa | grep -e brscan5
brotherdriver=$(find /etc/udev -iname "*brother*")
sudo vi $brotherdriver
# uncomment lines of mode and group

# There might have been a usermod in there somewhere. 
```

```sh
lpstat -l -e
# Got the IP from the printer
# 1.2.3.4
lpadmin -p oPrinter -v ipp://1.2.3.4/ipp/print -E -m everywhere
lpstat -p oPrinter -l

# Print just the first page of the file.
lp -d oPrinter -P 1 f8822.pdf 

# Remove
lpadmin -x oPrinter
# Verify
lpstat -l -e
```

I was also using a scanner. I included this because it involved some debugging, understanding what was going on, etc.

```
# Check for group membership. Should see my name here.
getent group | grep -Ei 'scan'
# If no name, add user to scanner group
sudo usermod -aG scanner $USER
groups $USER | grep -Ei "scan"

# Install the scanner software 
sudo dnf install -y simple-scan

# After that, use the scanner software like normal. Simple Scan takes a page at a time and combines it in the software.
# When I first tried to use Skanlite it crashed after each use because it wasn't resetting the USB driver within Skanlite after each use. Simple Scan spawned a new proc every time and that resolved the issue.

# Remove Scanner
sudo brsaneconfig5 -r DS-740D
sudo dnf remove brscan5 brscan-sane
# Verify by searching for anything installed with that name
rpm -qa | grep -i brscan
```

