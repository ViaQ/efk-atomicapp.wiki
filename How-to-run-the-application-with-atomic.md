This should work with any platform where the **atomic** command is available.  For example, on Fedora 22, first make sure **atomic** is installed:

    $ sudo dnf install atomic
    ...
    $ atomic --version
    1.4

Grab and build the individual images:

    $ for repo in docker-fluentd docker-elasticsearch docker-kibana docker-qpid-router efk-atomicapp ; do
      git clone https://github.com/BitScoutOrg/$repo
      cd $repo
      ./build-image.sh
      cd ..
    done

Create a persistent directory for elasticsearch:

    $ HOSTDIR=${HOSTDIR:-/var/lib/bitscout}
    $ ESHOSTDIR=${ESHOSTDIR:-$HOSTDIR/elasticsearch}
    $ sudo rm -rf $ESHOSTDIR
    $ sudo mkdir -p $ESHOSTDIR
    $ sudo chown -R $USER $ESHOSTDIR
    $ sudo chcon -Rt svirt_sandbox_file_t $ESHOSTDIR

Create a runtime directory for atomic temp files and other artifacts:

    $ sudo rm -rf bitscout-efk-atomicapp
    $ mkdir bitscout-efk-atomicapp

NOTE: You have to use sudo because atomic run uses sudo somehow to create files owned by root.

Run the app:

    $ cd bitscout-efk-atomicapp
    $ atomic run bitscout/efk-atomicapp

If you do a `docker ps` you should see the fluentd, kibana, elasticsearch, and qpid-router containers running.

To stop and erase the containers:

    $ docker stop `docker ps -q` ; docker rm `docker ps -qa`