The ViaQ rsyslog-collector application currently exposes a syslog data receiving port at 5141/udp. To forward logs from a system running rsyslog add the following file to your `/etc/rsyslog.d/` directory and restart rsyslog:

```shell
> cat 99-viaq-forward.conf
$ActionQueueFileName ViaQFwdRule # unique name prefix for spool files
$ActionQueueMaxDiskSpace 1g   # 1gb space limit (use as much as possible)
$ActionQueueSaveOnShutdown on # save messages to disk on shutdown
$ActionQueueType LinkedList   # run asynchronously
$ActionResumeRetryCount -1    # infinite retries if host is down
*.*       @@viaq.localdomain:5141
> sudo cp 99-viaq-forward.conf /etc/rsyslog.d
> sudo systemctl restart rsyslogd.service
```

Replace the `viaq.localdomain` hostname with a hostname or an IP address
assigned to your ViaQ instance, the rsyslog-collector component.

To test the configuration, you can use the `logger` command on the rsyslog node
and check that the message is visible in ViaQ/Kibana or ViaQ/Elasticsearch:

```
$ logger "Test message"
```
