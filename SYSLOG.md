
# Web01 setup
* Configure user and network
  * `Adduser henry`
  * `Usermod -aG wheel henry`
  * `Passwd henry ---`
  * `Nmtui `
* Set DNS and Gate way to DMZ interface on fw01(172.16.50.2) remember that the DMZ is a /29
* Configure HTTPD
  * `Sudo yum install httpd`
  * `sudo firewall-cmd --zone=public --add-port=80/tcp --permanent`
  * `sudo firewall-cmd --reload`


# Log01 setup

* Allow UDP and TCP traffic on port 514
  * `sudo firewall-cmd --zone=public --add-port=80/tcp --permanent`
  * `sudo firewall-cmd --reload`

