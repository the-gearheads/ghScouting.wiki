Hello, today I present to you my ramblings on creating the Raspberry Pi image to run ghScouting. Normally I would do this more formally, but I've made this image like 3 times now and I don't want anyone else to go through this pain again. I will lay out the entire remaking of the image as I go so it is clear how to replicate it in the future.

The reason I am remaking it yet again is because I accidentally created a [FrakenDebian](https://wiki.debian.org/DontBreakDebian#Don.27t_make_a_FrankenDebian) somehow, so I want to avoid someone trying to upgrade the Pi in the future and being greeting with a million unmet dependencies.

### Connecting to the Pi

First of all, grab the latest Raspberry Pi image and burn it to an SD card. Make sure to enable SSH by `touch ssh`ing in the boot partition. Through this guide I'm going to assume you're on the school network, which as of right now (July 2021) blocks SSH and for some reason downloading any archives using `apt`. You really have two options here:

1. Set up a wireless hotspot and connect Pi and laptop.
2. Set up a `Shared` Network with NetworkManager, connect Pi and tether hotspot to laptop.

I will be covering the second method because the first method is unbearably slow (in the shop), and also don't really require explanation anyways. The only caveat is that #2 require Linux (and NetworkManager obviously), but you should probably have a spare Linux machine lying around anyways (our main programming laptop as of now dual boots Manjaro and Windows).

First, run `nmtui` and select "Edit a connection". Add an Ethernet connection (or a Shared connection on older versions). Set IPv4 to automatic and IPv6 to Disabled (unless you, future reader, are in the good timeline where IPv6 support doesn't suck). Set `192.168.0.1` to the IPv4 Address and Gateway. Enable "Never use this network for the default route". Go back to the main `nmtui` menu and select "Activate a connection" and select your new Shared connection. You should now be able to connect the Pi and your hotspot tether and it should automatically supply internet to both the laptop and the Pi.

In order to connect to the Pi, you'll need to know the IP address of it. Use a tool like [Angry IP Scanner](https://angryip.org/) and just search the entire range of 192.168.0.0/24. You should see the IP address of the Pi after a few seconds. You should now be able to SSH into it. By the way, if you are trying to figure out how to SSH on Windows you will probably be recommended PuTTY. I would advise using WSL or Cygwin instead, because while PuTTY has a GUI, it makes SSH like 10x more complicated than it actual needs to be. All you need is `ssh pi@192.168.0.xx`, but PuTTY somehow turns this into like a 12 step process. Just get comfortable with the command line, because you'll be needing it for the rest of this project anyways.

### Basic Pi Setup

We need to do some maintenance before getting started. I like to rename the user and group from `pi` to something more appropriate (like ghscouting), and definitely change the default password for your Pi. In order to change the name, you probably have to log in as `root`, so just enable `PermitRootLogin` in the SSH config, log in as root, change the username with `usermod`, then disable `PermitRootLogin` again. Of course, change the password of the main user with `passwd`. Also change the hostname if you prefer (`hostnamectl set-hostname`, don't forget to edit `/etc/hosts/`)

You should probably upgrade your packages at this point, but this will take literally hours on a hotspot. You're better off just moving on, taking the Pi home and upgrading the packages there. It's not mandatory to continue, but you should do it sooner rather than later to make sure everything is up to date. If you do so, install the following packages as well, as we will be needing them later: `dnsmasq nginx python3 python3-venv`. Additionally, install `git` and clone this repo somewhere for later.

### DHCP server

First real thing to set up: DHCP server. This is the heart of what the Pi does, and allow all the laptops to connect to the Pi. I use `dnsmasq` for this purpose. It's not the greatest, but the only other viable option right now is ISC DHCP server which is far too complex for this system. Install it with `apt` (if you haven't yet), then edit the config as so. This is the config pulled straight from the previous iteration of ghScouting and honestly I have no idea which specific things are needed and what they actually do.

```
interface=eth0 # note: you may want to verify this first with `ip a`
listen-address=192.168.0.1
domain-needed
bogus-priv
log-queries
dhcp-range=192.168.0.1,192.168.0.150,12h
server=172.16.0.1
server=8.8.8.8
server=8.8.4.4
```

Now we have to make the Pi actually bind its ethernet interface as 192.168.0.1. We will use dhcpcd for this. Use this in the config (basically the example static IP configuration):
```
interface eth0
static ip_address=192.168.0.1/24
static ip6_address=fd51:42f8:caae:d92e::ff/64
static routers=192.168.0.1
static domain_name_servers=192.168.0.1 8.8.8.8 fd51:42f8:caae:d92e::1
denyinterfaces eth0
```

Make sure both dnsmasq and dhcpcd are enabled (they may already be, but better to be safe):
```
sudo systemctl enable --now dnsmasq dhcpcd
```

Time to reboot! You should now be able to connect directly to the Pi as a normal Ethernet connection. If you can't, god help you. At this point, my Pi works correctly so if yours does not you either messed something up or this configuration doesn't exactly work in whatever future version of things you're running.

### ghScouting

From this point on, you can SSH by just connecting a computer and running `ssh <username>@192.168.0.1`. Beautifully simple, no more remembering IP addresses. Additionally, to get Internet to the Pi you should either use a hotspot tethered over USB (good luck) or just connect to Wi-Fi (standard raspi wifi setup, then delete 192.168.0.1 as the default gateway. Reboot to reset back to normal). Anyways, we need nginx and this repo, so download them on to the Pi if you haven't yet. You can decide where you want to actually put the repo, I usually just throw it in the main user's home directory (in my case /home/ghscouting/ghscouting). 

Now you can create your virtual enviornment! The specifics of each command is out of scope for this (already giant) article, so just run them and hope it works if you don't understand this.
```
python3 -m venv venv
venv/bin/pip3 install -r requirements.txt
venv/bin/pip3 install uwsgi
```

Now, a quick test run: 

```
venv/bin/uwsgi --ini ghscouting.ini
```

Great, let's get to setting up nginx as a proxy server.

# Nginx



---
TO BE CONTINUED