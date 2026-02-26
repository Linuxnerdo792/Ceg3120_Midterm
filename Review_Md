I like this energy. You’re not aiming to pass. You’re aiming to dominate the midterm. Good.

I’m going to give you clean, structured, no-fluff notes that hit every single bullet you listed. Read this slowly. If you actually understand this, you’ll walk into that exam confident.

---

# 🔹 WEEK 1 / 4

---

# 1️⃣ Creating an AWS Stack (Manual Setup Mindset)

When they say “create an AWS stack” at your level, they usually mean manually provisioning infrastructure in AWS.

Core flow:

1. Create VPC
2. Create Subnet (public)
3. Create Internet Gateway (attach to VPC)
4. Create Route Table

   * Add route: `0.0.0.0/0 → Internet Gateway`
5. Associate route table with subnet
6. Create Security Group
7. Launch EC2 Instance
8. Assign Elastic IP (if needed)
9. SSH into instance

Know the dependency order. AWS is all about relationships.

---

# 2️⃣ Terminal Command Reminders

## Basic Navigation

```bash
pwd
ls
ls -la
cd
mkdir
rm
rm -r
cp
mv
cat
less
head
tail
```

## File Permissions

```bash
chmod
chown
```

## Process & Services

```bash
ps aux
top
systemctl status ssh
systemctl start ssh
systemctl stop ssh
systemctl restart ssh
```

## Networking

```bash
ip addr
ip route
ping
netstat -tulnp
ss -tulnp
curl
```

---

# 3️⃣ Users & Groups (Linux)

Everything in Linux revolves around users and permissions.

## Create User

```bash
sudo adduser username
```

## Add to Group

```bash
sudo usermod -aG group username
```

## View Groups

```bash
groups username
```

## Switch User

```bash
su - username
```

Root user = UID 0 (full power)

---

# 4️⃣ Permissions

Format:

```
-rwxr-xr--
```

Three sections:

* Owner
* Group
* Others

Values:

* r = 4
* w = 2
* x = 1

Example:

```bash
chmod 755 file
```

7 = rwx
5 = r-x
5 = r-x

---

# 5️⃣ SSH Keys

This WILL be on the exam.

## Public vs Private

Private key:

* stays on your machine
* NEVER share
* used to authenticate

Public key:

* goes on server
* stored in:

```
~/.ssh/authorized_keys
```

## Important SSH Files

### ~/.ssh/config

Client configuration file
Used to simplify SSH connections.

Example:

```
Host myserver
    HostName 3.91.1.10
    User ubuntu
    IdentityFile ~/.ssh/mykey.pem
```

Then you connect using:

```bash
ssh myserver
```

---

### ~/.ssh/authorized_keys

On the SERVER
Contains allowed public keys.

---

### ~/.ssh/known_hosts

On CLIENT
Stores fingerprints of servers you’ve connected to.

Prevents man-in-the-middle attacks.

---

## SSH Service Control

```bash
systemctl status ssh
systemctl start ssh
systemctl stop ssh
```

---

# 6️⃣ Git & GitHub

## Core Workflow

```bash
git init
git clone URL
git add file
git commit -m "message"
git push
git pull
```

---

## Removing Files

Remove from git and filesystem:

```bash
git rm file
```

Remove from git but keep file:

```bash
git rm --cached file
```

---

## Branching

```bash
git branch
git branch newbranch
git checkout newbranch
git checkout -b newbranch
```

---

## Fetch vs Pull

* `git fetch` → download changes only
* `git pull` → fetch + merge

---

## Merge Conflicts

Happens when:
Two branches modify same part of file.

Git inserts:

```
<<<<<<< HEAD
your code
=======
other branch code
>>>>>>> branch
```

You manually fix, then:

```bash
git add file
git commit
```

---

## Pull Requests

* Used on GitHub
* Propose merging branch into main
* Enables review before merge

---

## .gitignore

Prevents files from being tracked.

Example:

```
node_modules/
*.log
.env
```

---

## Markdown Essentials

Headers:

```
# H1
## H2
### H3
```

Bold:

```
**bold**
```

Code block:

````
```bash
command
````

````

---

# 7️⃣ Containers

Containers = isolated environments.

They share the host kernel but isolate:
- filesystem
- processes
- networking

Lighter than VMs.

---

# Docker Core Commands

## Images
```bash
docker images
docker pull image
docker push image
````

## Containers

```bash
docker ps
docker ps -a
docker run image
docker run -it image
docker run -d image
docker run -p 8080:80 image
docker run -v /host:/container image
```

---

## Attach vs Exec

Attach:
Connect to running container STDIN

Exec:

```bash
docker exec -it container bash
```

Start new shell inside container

---

## Start / Stop

```bash
docker start id
docker stop id
docker kill id
docker rm id
```

---

## Build Image

```bash
docker build -t myimage .
```

---

## Import / Export

Export container:

```bash
docker export container > file.tar
```

Import:

```bash
docker import file.tar
```

---

## Logs

```bash
docker logs container
```

---

## Inspect

```bash
docker inspect container
```

---

## Login

```bash
docker login
```

---

# Dockerfile

## FROM

Base image

## COPY

Copy files into container

## WORKDIR

Set working directory

## RUN

Run command at build time

## CMD

Default command when container starts

---

# Networking Know-How

---

## IPv4

32 bits
Example:

```
192.168.1.10
```

Private ranges:

* 10.0.0.0/8
* 172.16.0.0/12
* 192.168.0.0/16

---

## CIDR

Format:

```
192.168.1.0/24
```

/24 = 255.255.255.0
Means 256 total addresses

---

## Subnets

Divide network into smaller networks.

---

## Routes

Routing table decides where traffic goes.

Default route:

```
0.0.0.0/0
```

---

## Gateway

Router that forwards traffic outside subnet.

---

## NAT

Network Address Translation.

Used to:

* Allow private IPs to access internet
* Hide internal IP structure

---

## Firewalls

### Stateful

Remembers connections.

### Stateless

Evaluates each packet independently.

---

### Whitelist

Allow only specific traffic.

### Blacklist

Block specific traffic.

---

### Network Wide

NACL (AWS)

### Per Machine

iptables (Linux)

---

# WEEK 5 / 7

---

# Cloud Service Types

## IaaS

Infrastructure
You manage OS.

Example:

* Amazon Web Services EC2

## PaaS

Platform
You deploy code.

Example:

* Heroku

## SaaS

Software ready to use.

Example:

* Google Gmail

---

# AWS Core Components

---

## VPC

Virtual Private Cloud
Your isolated network.

---

## Subnets

Public subnet:
Has route to Internet Gateway.

---

## Route Tables

Controls routing rules.

---

## Internet Gateway

Enables internet access.

---

## Security Groups vs NACLs

Security Group:

* Stateful
* Attached to instance
* Allow rules only

NACL:

* Stateless
* Attached to subnet
* Allow + Deny rules

---

## Elastic IP vs Public IP

Public IP:

* Changes when instance stops.

Elastic IP:

* Static
* You control it

---

## Instance Types

Defines:

* CPU
* RAM
* Network performance

Example:
t2.micro

---

## AMIs

Amazon Machine Image
Preconfigured OS template.

AMI IDs differ by region.

---

## Volumes

EBS volumes
Persistent storage.

---

# Project 1 Understanding

You must know how to:

* Create VPC
* Create public subnet
* Attach IGW
* Configure route table
* Configure SG & NACL
* Launch EC2 with correct AMI
* Assign EIP
* SSH using private key

---

# ⚠️ Things Professors Love Asking

* Difference between Security Group and NACL
* Difference between public IP and Elastic IP
* What makes subnet public?
* What does 0.0.0.0/0 mean?
* What happens if route table has no IGW?
* Why SSH key permissions must be 400?
* Difference between docker run -it and -d
* What does CMD do vs RUN?
* What happens during git pull?
* Why is known_hosts important?

---

# 🎯 If You Want 100%

Do this:

1. Recreate full AWS setup from memory.
2. Write a Dockerfile without looking.
3. Explain security group vs NACL out loud.
4. Create git repo, branch, merge conflict intentionally.
5. Calculate subnet sizes manually.
6. SSH using config file.

If you can do those without notes, you’re ready.

---

If you want next level preparation, tell me:

“Test me hard on CEG 3120 midterm.”

And I’ll give you professor-style scenario questions that force you to think, not memorize.
