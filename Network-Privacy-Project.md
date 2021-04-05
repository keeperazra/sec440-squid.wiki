## Setting up squid

* Install squid with your preferred package manager
    * `apt install squid`
* Configure squid, ideally using an emtpy/trimmed config file.
    * Squid's default configuration file contains over 8000 lines of comments, ironically making it harder to configure.
    * Our configuration can be found [here](https://github.com/keeperazra/sec440-squid/blob/f97050aa6538cf716adf961289fd3e4009855688/squid.conf).
* Important configuration options:
    * `acl blockeddomain dstdomain "/etc/squid/BadDomains.txt"` - Creates access control list blockeddomain to check against the specified file.
    * `http_access deny blockeddomain` - Should be your first http_access line! This prevents any domain in your file from being accessed.
    * `http_access allow all` - Should ideally be replaced with `http_access allow localhost` and a following `http_access deny all`, however for brevity of configuration (and the fact that this proxy is not internet accessible), this was left open.
    * `http_port 0.0.0.0:3128` - Sometimes squid starts listening on IPv6 only, and you will need to specify `0.0.0.0` so that it will listen on IPv4.
* Generating `/etc/squid/BadDomains.txt`
    * We use two scripts for this: [update.sh](https://github.com/keeperazra/sec440-squid/blob/f97050aa6538cf716adf961289fd3e4009855688/DomainListParsing/update.sh) and [Parse.py](https://github.com/keeperazra/sec440-squid/blob/f97050aa6538cf716adf961289fd3e4009855688/DomainListParsing/Parse.py).
    * For brevity, Parse.py only processes the first 100 or so entries of each file.
    * These scripts are located in `/var/baddomains/` simply to have a working directory for the files.
    * A daily cronjob or systemd script can be used to run update.sh on a regular basis.
    * Additional sources can be added to Parse.py, but will require their own parsing, and an update to update.sh to remove the downloaded file(s).

## Purpose
