It accepts calls from servers in /etc/kamailio/dispatcher.list

If the dispatcher line has delname=1 it is also remove CALLERID(name) - required for vicidial server

After that, it forward calls to a single server described in etc/kamailio/local_ips.cfg as **DEFAULT_GATEWAY**

