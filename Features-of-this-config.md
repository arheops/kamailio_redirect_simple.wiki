It accepts calls from servers in [dispatcher.list](https://github.com/arheops/kamailio_redirect_simple/blob/main/kamailio/dispatcher.list)

If the dispatcher line has delname=1 it is also remove CALLERID(name) - required for vici-dial server

After that, it forward calls to a single server described in [etc/kamailio/local_ips.cfg](https://github.com/arheops/kamailio_redirect_simple/blob/main/kamailio/local_ips.cfg) as **DEFAULT_GATEWAY**

