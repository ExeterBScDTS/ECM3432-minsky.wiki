```
Setting up isc-dhcp-server (4.3.5-3+deb9u1) ...
Generating /etc/default/isc-dhcp-server...
Job for isc-dhcp-server.service failed because the control process exited with error code.
See "systemctl status isc-dhcp-server.service" and "journalctl -xe" for details.
invoke-rc.d: initscript isc-dhcp-server, action "start" failed.
● isc-dhcp-server.service - LSB: DHCP server
   Loaded: loaded (/etc/init.d/isc-dhcp-server; generated; vendor preset: enabled)
   Active: failed (Result: exit-code) since Fri 2019-01-04 19:53:26 UTC; 57ms ago
     Docs: man:systemd-sysv-generator(8)
  Process: 5775 ExecStart=/etc/init.d/isc-dhcp-server start (code=exited, status=1/FAILURE)

Jan 04 19:53:24 raspberrypi systemd[1]: Starting LSB: DHCP server...
Jan 04 19:53:24 raspberrypi isc-dhcp-server[5775]: Launching both IPv4 and IPv6 servers (please configure INTERFACE…other).
Jan 04 19:53:24 raspberrypi dhcpd[5787]: Wrote 0 leases to leases file.
Jan 04 19:53:26 raspberrypi isc-dhcp-server[5775]: Starting ISC DHCPv4 server: dhcpdcheck syslog for diagnostics. .…failed!
Jan 04 19:53:26 raspberrypi isc-dhcp-server[5775]:  failed!
Jan 04 19:53:26 raspberrypi systemd[1]: isc-dhcp-server.service: Control process exited, code=exited status=1
Jan 04 19:53:26 raspberrypi systemd[1]: Failed to start LSB: DHCP server.
Jan 04 19:53:26 raspberrypi systemd[1]: isc-dhcp-server.service: Unit entered failed state.
Jan 04 19:53:26 raspberrypi systemd[1]: isc-dhcp-server.service: Failed with result 'exit-code'.
```

```
sudo /etc/init.d/isc-dhcp-server start

$ systemctl status isc-dhcp-server.service
● isc-dhcp-server.service - LSB: DHCP server
   Loaded: loaded (/etc/init.d/isc-dhcp-server; generated; vendor preset: enabled)
   Active: failed (Result: exit-code) since Fri 2019-01-04 19:56:14 UTC; 16s ago
     Docs: man:systemd-sysv-generator(8)
  Process: 5866 ExecStart=/etc/init.d/isc-dhcp-server start (code=exited, status=1/FAILURE)

Jan 04 19:56:12 raspberrypi dhcpd[5878]: 
Jan 04 19:56:12 raspberrypi dhcpd[5878]: 
Jan 04 19:56:12 raspberrypi dhcpd[5878]: Not configured to listen on any interfaces!
Jan 04 19:56:12 raspberrypi dhcpd[5878]: 
Jan 04 19:56:14 raspberrypi isc-dhcp-server[5866]: Starting ISC DHCPv4 server: dhcpdcheck syslog for diagnostics. ... faile
Jan 04 19:56:14 raspberrypi isc-dhcp-server[5866]:  failed!
Jan 04 19:56:14 raspberrypi systemd[1]: isc-dhcp-server.service: Control process exited, code=exited status=1
Jan 04 19:56:14 raspberrypi systemd[1]: Failed to start LSB: DHCP server.
Jan 04 19:56:14 raspberrypi systemd[1]: isc-dhcp-server.service: Unit entered failed state.
Jan 04 19:56:14 raspberrypi systemd[1]: isc-dhcp-server.service: Failed with result 'exit-code'.
```

See http://www.heystephenwood.com/2013/06/use-your-raspberry-pi-as-dns-cache-to.html

See https://www.raspberrypi.org/forums/viewtopic.php?t=138730#p938306

