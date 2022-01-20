
# FW01 setup

* User: Vyos
* Pass: ********
* Configure hostname
  * `Configure `
  * `Set system host-name fw1-henry`
  * `Commit`
  * `Save `
  * `Exit`
  * `Restart until you get the good hostname`
* Configure network interfaces (eth0 (WAN) eth1 (DMZ) and eth2 (LAN))
  * `Configure`
  * `Delete interfaces ethernet eth0 address dhcp`
  * `Set interfaces ethernet eth0 address 10.0.17.117/24`
  * `Set interface ethernet eth0 description SEC350-WAN`
  * `Commit `
  * `Save`
* Configure NAT and DNS forwarding on FW01