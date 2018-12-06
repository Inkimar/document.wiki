https://www.elastic.co/guide/index.html

https://www.elastic.co/webinars/getting-started-elasticsearc

https://www.elastic.co/guide/en/elasticsearch/reference/6.x/docker.html

[production mode](https://www.elastic.co/guide/en/elasticsearch/reference/6.x/docker.html#docker-cli-run-prod-mode)

**- add to document about the 'stage server' -**

`linux`

`The vm.max_map_count setting should be set permanently in /etc/sysctl.conf:`

`$ grep vm.max_map_count /etc/sysctl.conf`
`vm.max_map_count=262144`

`To apply the setting on a live system type: sysctl -w vm.max_map_count=262144`

kontrollera:
* `$ curl http://127.0.0.1:9200`
* `$ curl http://127.0.0.1:9200/_cat/health`
 
# Configuring Elasticsearch with Docker
https://www.elastic.co/guide/en/elasticsearch/reference/6.x/docker.html#docker-configuration-methods
* Elasticsearch loads its configuration from files under /usr/share/elasticsearch/config/.
* [Configuring Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/6.x/settings.html)
* [JVM options](https://www.elastic.co/guide/en/elasticsearch/reference/6.x/jvm-options.html)
* elasticsearch.yml
* 'Verify the `init system` for the Docker daemon is already setting those'
*  se -> --ulimit nofile=65536:65536 

# Notes for production use and defaults
https://www.elastic.co/guide/en/elasticsearch/reference/6.x/docker.html#_notes_for_production_use_and_defaults

* uid:gid 1000:1000
* "It is important to ensure increased ulimits for nofile and nproc are available for the Elasticsearch containers. Verify the init system for the Docker daemon is already setting those to acceptable values and, if needed, adjust them in the Daemon, or override them per container, for example using docker run: "

***


## ulimit ("User limits" ) 
https://www.elastic.co/guide/en/elasticsearch/reference/6.x/docker.html#_notes_for_production_use_and_defaults

"User limits - limit the use of system-wide resources." 
https://ss64.com/bash/ulimit.html
https://www.tecmint.com/increase-set-open-file-limits-in-linux/

"In Linux, you can change the maximum amount of open files. You may modify this number by using the ulimit command"

* docker exec elasticsearch /bin/bash -c 'ulimit -Hn && ulimit -Sn && ulimit -Hu && ulimit -Su' 
* cat /proc/sys/fs/file-max (The number you will see, shows the number of files that a user can have opened per login session.) (1621466)
*  ulimit -Hn : '-H' check hard limit , '-n open file descriptors' - 4096 (my laptop) 
*  ulimit -Sn : '-S' check soft limit , '-n open file descriptors' - 1024 (my laptop) 

* ulimit -n :  '-n' The maximum _number of open file descriptors_.
* ulimit -u :  '-u' The maximum _number of processes_ available to a single user

With the above command the changes you have made will only remain active until the next reboot. If you wish to apply them permanently, you will have to edit the following file:

***

vi /etc/sysctl.conf

till exempel, lägg till följande i filen:
fs.file-max=500000

## Swapping
https://www.elastic.co/guide/en/elasticsearch/reference/6.x/docker.html#_notes_for_production_use_and_defaults

"Swapping needs to be disabled for performance and node stability."
-e "bootstrap.memory_lock=true" --ulimit memlock=-1:-1

## Other settings

1. ES_JAVA_OPTS environment to set the heap size
2. Pin your deployments to a specific version of the Elasticsearch Docker image. For example, docker.elastic.co/elasticsearch/elasticsearch:6.6.0
3. Always use a volume bound on /usr/share/elasticsearch/data (we do, see volumes and 'es_data'), fast I/O ? advanced Docker volume plugins ->  https://docs.docker.com/engine/extend/legacy_plugins/ 
4. devicemapper, storage driver - make sure you are not using the default `loop-lvm`, configure the docker-engine to use `direct-lvm` instead (https://docs.docker.com/storage/storagedriver/device-mapper-driver/)

### configure docker with the devicemapper storage driver ( we probably do not need the devicemapper ...)
'if you are using the devicemapper storage driver' - guess we are not
meet the prerequisites
update the /etc/docker/daemon.json

1. Use the `docker info` command and look for Storage Driver.
2. Look for 'Data loop file:' and 'Metadata loop file' 
3. Data loop file and a Metadata loop file are on files under /var/lib/docker/devicemapper

For production:
https://docs.docker.com/storage/storagedriver/device-mapper-driver/#configure-direct-lvm-mode-for-production

### overlay2 , tips from Manash
The daemon.json looks like this.

{
    "storage-driver":"overlay2"
}


Also , overlay2 is the preferred storage driver, for all currently supported Linux distributions, and requires no extra configuration.
https://docs.docker.com/storage/storagedriver/select-storage-driver/

### logging driver ..
https://docs.docker.com/config/containers/logging/configure/#configure-the-default-logging-driver
"Consider centralizing your logs by using a different logging driver. Also note that the default json-file logging driver is not ideally suited for production use. " 
"Each Docker daemon has a default logging driver, which each container uses unless you configure it to use a different logging driver." - there are 'logging drivers plugins'

## Next steps
* Learn how to configure Elasticsearch.
* Configure important Elasticsearch settings.
* Configure important system settings. 

# Configuring Elasticsearch
https://www.elastic.co/guide/en/elasticsearch/reference/6.x/settings.html

* elasticsearch.yml for configuring Elasticsearch
* jvm.options for configuring Elasticsearch JVM settings
* log4j2.properties for configuring Elasticsearch logging 

# important System Configuration
https://www.elastic.co/guide/en/elasticsearch/reference/6.x/system-config.html

# Setting the JVM options
https://www.elastic.co/guide/en/elasticsearch/reference/6.x/jvm-options.html

* "You should **rarely** need to change Java Virtual Machine (JVM) options. If you do, the most likely change is setting the heap size. The remainder of this document explains in detail how to set JVM options."
* "is via the jvm.options configuration file"
* When using the RPM or Debian packages, ES_JAVA_OPTS can be specified in the system configuration file.

# Monitoring Elasticsearch ?
https://www.elastic.co/guide/en/elasticsearch/reference/6.x/es-monitoring.html


