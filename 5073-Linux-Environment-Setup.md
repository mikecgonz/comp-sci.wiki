# What’s going to happen here

Relying purely on Claude for this map, because I’m not that creative:
```
Your Mac (macOS, Intel)
 └─ VirtualBox: the hypervisor
     └─ Ubuntu 22.04 VM: a full Linux computer
         └─ Docker: containers
             └─ containerlab: virtual networks built from containers
```

# Install Virtualbox and Vagrant

We’re running a few installations:
* Virtualbox is a hypervisor. You’re going to chunk out a piece of your computer and make it look like wholly another computer. Yeah, oversimplification, but I’m tired and this explanation is good enough.
* Vegrant automates the part of building out the virtual machine (the chunked out piece). You’ll see.

`````` powershell
brew install --cask virtualbox vagrant
``````

# Version Check
`````` powershell
vagrant --version
VBoxManage --version
git --version
``````

Vagrant 2.4.9\
7.2.22r175245\
git version 2.50.1 (Apple Git-155)

# Clone Repo

Now I’m going to create a directory, switch to it, and then git clone the week 1 repo to a new folder structure. Finally, I’m going to change to the intro directory inside the repo.

`````` powershell
mkdir -p ~/cu/linux && cd ~/cu/linux
git clone https://github.com/eric-keller/npp-linux-01-intro.git
cd npp-linux-01-intro
``````

# Adjust Vagrantfile Memory Usage

Now I’m going to open Vagrantfile to make an adjustment to the default automated build.

`````` powershell
open -e Vagrantfile
``````
File opens.

<img height=50% width=50% src="https://github.com/user-attachments/assets/0718dab4-2e04-4d93-ab9c-d8cd1f17f387" /></img>

Replace vb.cpus with 2 and vb.memory with 4096. This allocates more cpu and ram to this VM because I have enough to spare. The more I allocate, the more effectively the VM can run.

Save.

# Build the VM

Now run:

`````` powershell
vagrant up
``````
This will take a while. It’s doing the following:
* It’s grabbing ubuntu/jammy64, a prebuilt Ubuntu 22.04 disk image
* Created the VM in Virtualbox
* It set up default networking. "VirtualBox puts the VM behind NAT, the way your home router sits in front of your devices. It also forwarded a port on your Mac (2222) to the VM's SSH port (22). That's how vagrant ssh gets in.” <- Claude note
* Set up SSH keys, so you don’t need a password
* Shared the project folder into the VM at /vagrant.

# Log-in

Mobaxterm is Windows-only; won’t work on a Mac. You can use the Mac terminal instead directly to get to 127.0.0.1, port 2222. If you need a gui, you can install XQuartz and call it with `vagrant ssh -- -X`

`````` powershell
vagrant ssh
``````

This opens a secure shell into the VM. From one on, we’re working in the virtual machine. 

You know this because the prompt becomes `vagrant@ubuntu-jammy:`

# Inside the VM
`````` powershell
docker run hello-world
containerlab version
ifconfig
free -h
nproc
``````

* Runs a docker “hello world” test
* Gets the version of containerlab
* ifconfig "lists the network interfaces with their IP addresses, MAC addresses, and traffic counters.” <- Claude provided this
* Last two rows show free and allocated memory

You’ll get a wall of text and some ascii art logo

# List the repo files

`````` powershell
ls /vagrant
``````

Might as well pull in week 2 while we’re at it…
`````` powershell
cd ~ && git clone https://github.com/eric-keller/npp-linux-02-router.git
``````

<img width=50% height=50% alt="image" src="https://github.com/user-attachments/assets/7e3fc559-8741-4d1c-a81b-3e80c8e526b5" />

# Close out
Suspend when done…
`````` powershell
exit
vagrant suspend
``````

# Restart
When you need to restart the virtual machine, just enter:

`````` powershell
vagrant resume
``````