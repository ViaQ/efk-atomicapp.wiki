# QuickStart Instructions

This should work with any platform where the **atomic** command is available.  For example, on Fedora 22, first make sure **atomic** is installed:

    $ sudo dnf install atomic
    ...
    $ sudo atomic --version
    1.7

Run the app:

    $ curl https://raw.githubusercontent.com/BitScoutOrg/efk-atomicapp/master/answers.conf.testing > answers.conf
    $ sudo atomic run --opt3="--answers=./answers.conf" bitscout/efk-atomicapp

If you do a `docker ps` you should see the rsyslog, kibana, elasticsearch, and qpid-router containers running.  NOTE: `atomic run` should pull all of the necessary images from dockerhub using the `latest` tag.

    $ docker ps
    CONTAINER ID        IMAGE                               COMMAND                  CREATED             STATUS              PORTS                                            NAMES
    ce68030c4f81        bitscout/rsyslog-collector:latest   "/bin/sh -c /usr/sbin"   4 hours ago         Up 4 hours          5141/tcp, 0.0.0.0:5141->5141/udp                 bitscout-rsyslog-collector
    5d49a34aeea9        bitscout/fluentd:latest             "fluentd"                4 hours ago         Up 4 hours          10514/tcp, 0.0.0.0:10514->10514/udp              bitscout-fluentd
    0a4d8bd93fca        bitscout/kibana:latest              "sh /opt/app-root/src"   4 hours ago         Up 4 hours          0.0.0.0:5601->5601/tcp                           bitscout-kibana
    a5a4fd8ece96        bitscout/qpid-router:latest         "/bin/sh -c /usr/sbin"   4 hours ago         Up 4 hours          0.0.0.0:5672->5672/tcp                           bitscout-qpid-router
    0318dcba436b        bitscout/elasticsearch:latest       "sh /opt/app-root/src"   4 hours ago         Up 4 hours          0.0.0.0:9200->9200/tcp, 0.0.0.0:9300->9300/tcp   bitscout-elasticsearch

# Testing

### Firewall

If you are having connection problems with rsyslog, elasticsearch, etc. you may need to tell your firewall to allow connections from docker containers.

    ## find the docker interface
    $ ip addr | grep docker
    6: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
        inet 172.17.42.1/16 scope global docker0
    ## the interface is "docker0"
    ## add this interface as trusted to your firewall - this is for a Fedora workstation
    $ sudo firewall-cmd --zone=FedoraWorkstation --add-interface=docker0
    $ sudo firewall-cmd --permanent --zone=FedoraWorkstation --add-interface=docker0

### IPv6/UDP

By default, rsyslog listens to UDP and IPv6.  If you use something like ncat to send messages to the rsyslog listener, you will need to use the -u and -6 flags:

    $ cat file.log | ncat -u -6 localhost6 5141

### Testing with make_rfc5424.py

Use
```
   $ curl https://raw.githubusercontent.com/BitScoutOrg/efk-atomicapp/master/make-rfc5424.py > make_rfc5424.py
   $ python make_rfc5424.py localhost6 5141
```
to send a bunch of syslog RFC 5424 formatted messages to the rsyslog-collector app.

Use

    $ curl http://localhost:9200/_search | python -mjson.tool

to test if Elasticsearch is working, and use

    $ firefox http://localhost:5601

to go to the Kibana homepage.

# Cleaning Up

To stop and erase the containers:

    $ docker stop `docker ps -q` ; docker rm `docker ps -qa`

# Using Persistent Elasticsearch Volume

Make sure SELinux is active:

    $ getenforce
    Permissive

Create a persistent directory for elasticsearch:

    $ HOSTDIR=${HOSTDIR:-/var/lib/bitscout}
    $ ESHOSTDIR=${ESHOSTDIR:-$HOSTDIR/elasticsearch}
    $ sudo rm -rf $ESHOSTDIR
    $ sudo mkdir -p $ESHOSTDIR
    $ sudo chown -R $USER $ESHOSTDIR
    $ sudo chcon -Rt svirt_sandbox_file_t $ESHOSTDIR

To verify this has passed correctly you can verify SELinux attributes for the directory:

    $ ls -ldZ $ESHOSTDIR
    drwxr-xr-x. 2 lvlcek root system_u:object_r:svirt_sandbox_file_t:s0 4096 Dec  2 11:39 /var/lib/bitscout/elasticsearch

# Building Images

If the images are not available, build them from the BitScoutOrg git repos:

Grab and build the individual images:

    $ for repo in fluentd elasticsearch kibana qpid-router rsyslog-collector ; do
      git clone https://github.com/BitScoutOrg/docker-$repo
      cd $repo
      ./build-image.sh
      cd ..
      git clone https://github.com/BitScoutOrg/nulecule-$repo
      cd $repo
      ./build-image.sh
      cd ..
    done
    $ git clone https://github.com/BitScoutOrg/efk-atomicapp
    $ cd efk-atomicapp
    $ ./build-image.sh

