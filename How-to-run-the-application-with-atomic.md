This should work with any platform where the **atomic** command is available.  For example, on Fedora 22, first make sure **atomic** is installed:

    $ sudo dnf install atomic
    ...
    $ atomic --version
    1.4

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
    $ wget https://github.com/BitScoutOrg/efk-atomicapp/blob/master/answers.conf
    $ atomic run bitscout/efk-atomicapp
    OR
    $ atomic run bitscout/efk-atomicapp --provider=docker # run without answers.conf

If you do a `docker ps` you should see the fluentd, kibana, elasticsearch, and qpid-router containers running.  NOTE: `atomic run` should pull all of the necessary images from dockerhub using the `latest` tag.

To stop and erase the containers:

    $ docker stop `docker ps -q` ; docker rm `docker ps -qa`

If the images are not available, build them from the BitScoutOrg git repos:

Grab and build the individual images:

    $ for repo in fluentd elasticsearch kibana qpid-router rsyslog ; do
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

