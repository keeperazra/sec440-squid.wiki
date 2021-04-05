## Setting up squid

* Install squid with your preferred package manager
    * `apt install squid / yum install squid`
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
    * Additional sources can be added to Parse.py, but will require their own parsing, and an update to update.sh to remove the downloaded 
file(s).
    * The format for blacklisted hostnames should be simply the hostname. Each entry should be separated by a new line. Once Parse.py is run everything will be put into a single list that Squid will reference

## Purpose
This setup allows us to accomplish multiple possible tasks at once.
1. We can restrict outbound network traffic based on domain names or IP addresses (note: this would be used like `acl badips dst "/etc/squid/badips.txt"`). Our demonstration and configuration is built on domain names.
2. We can have a host with no actual access to the internet still be able to have (restricted) access to the internet, as long as it can connect to the proxy server.
3. We can have a web server on a private subnet become accessible to users of the proxy. If the proxy is not in use, they will not be able to access the web server. This can be used to hid the web content, and is more effective if connecting to the proxy requires a password.

In the demonstration, we cover all three of these things. However, it is worth noting that we did not go for authentication. Mostly due to the fact that most authentication methods other than basic are not easy to setup, and that basic sends usernames and passwords in plaintext, which seems counterintuitive in a **Network Privacy Project**. Additionally, the focus of this project was on the first point, while the second and third are more of auxiliary objectives. Worth a thought, but not necessary for completion.