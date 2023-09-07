
## Install

https://www.digitalocean.com/community/tutorials/how-to-create-a-high-availability-setup-with-heartbeat-and-reserved-ips-on-ubuntu-16-04

`apt-get install python3-requests heartbeat -y`

`curl -L -o /usr/local/bin/assign-ip http://do.co/assign-ip`

`chmod a+x /usr/local/bin/assign-ip`

Copy folders 

/etc/ha.d/

/etc/init.d/floatip

Add to crontab (on both)

@reboot mkdir /run/heartbeat/

Edit /etc/ha.d/ha.cf and copy to another host

Do on both

`mkdir /run/heartbeat`

`systemctl enable heartbeat`

`systemctl start heartbeat`


## For check status

cl_status nodestatus sf2.out.sipnex.ca

cl_status nodestatus sf3.out.sipnex.ca
