# Kamailio simple redirect server(stateless)

# Installation instructions
## Pre-requests

* Digital Ocean server. Minimal DO droplet server recommended for start. You can upgrade in the future if needed
* Debian GNU/Linux 11 (bullseye)
* Attached reserved IP https://cloud.digitalocean.com/networking/reserved_ips
* Linux shell experience.

## Installation
Issue this command via console on the server

apt-get update -y && apt-get upgrade -y
apt-get install kamailio kamailio-outbound-modules rsync screen  -y

Copy kamailio folder to /etc/kamailio/

/etc/firewall.sh

echo "set mouse=r">/root/.vimrc






