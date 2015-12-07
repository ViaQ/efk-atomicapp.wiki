The BitScout rsyslog-collector application currently exposes a syslog data receiving port at 5141/udp. To forward logs from a system running rsyslog add the following file to your `/etc/rsyslog.d/` directory and restart rsyslog:

```shell
> cat 99-bitscout-forward.conf
$ActionQueueFileName BitScoutFwdRule # unique name prefix for spool files
$ActionQueueMaxDiskSpace 1g   # 1gb space limit (use as much as possible)
$ActionQueueSaveOnShutdown on # save messages to disk on shutdown
$ActionQueueType LinkedList   # run asynchronously
$ActionResumeRetryCount -1    # infinite retries if host is down
*.*       @@bitscout.localdomain:5141
> sudo cp 99-bitscout-forward.conf /etc/rsyslog.d
> sudo systemctl restart rsyslogd.service
```

Replace the `bitscout.localdomain` hostname with a hostname or an IP address
assigned to your BitScout instance, the rsyslog-collector component.

To test the configuration, you can use the `logger` command on the rsyslog node
and check that the message is visible in BitScout/Kibana or BitScout/Elasticsearch:

```
$ logger "Test message"
```
