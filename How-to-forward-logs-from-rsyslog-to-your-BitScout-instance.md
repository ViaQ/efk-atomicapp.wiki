The BitScout multi-container application currently exposes a syslog data receiving port at 5140/tcp. To forward logs from a system running rsyslog add the following file to your `/etc/rsyslog.d/` directory and restart rsyslog:

```
# cat 99-bitscout-forward.conf
*.*       @@bitscout.localdomain:5140
# cp 99-bitscout-forward.conf /etc/rsyslog.d
# systemctl restart rsyslogd.service
```

Replace the `bitscout.localdomain` hostname with a hostname or an IP address
assigned to your BitScout instance.

To test the configuration, you can use the `logger` command on the rsyslog node
and check that the message is visible in BitScout/Kibana:

```
$ logger "Test message"
```
