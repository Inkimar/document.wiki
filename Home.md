https://www.elastic.co/guide/index.html

https://www.elastic.co/webinars/getting-started-elasticsearc

https://www.elastic.co/guide/en/elasticsearch/reference/6.x/docker.html

[production mode](https://www.elastic.co/guide/en/elasticsearch/reference/6.x/docker.html#docker-cli-run-prod-mode)

`linux`

`The vm.max_map_count setting should be set permanently in /etc/sysctl.conf:`

`$ grep vm.max_map_count /etc/sysctl.conf`
`vm.max_map_count=262144`

`To apply the setting on a live system type: sysctl -w vm.max_map_count=262144`

kontrollera:
`$ curl http://127.0.0.1:9200
{
  "name" : "qEtCytB",
  "cluster_name" : "docker-cluster",
  "cluster_uuid" : "LTHZGHeGQIaHYqSoyQd8Rw",
  "version" : {
    "number" : "6.5.1",
    "build_flavor" : "default",
    "build_type" : "tar",
    "build_hash" : "8c58350",
    "build_date" : "2018-11-16T02:22:42.182257Z",
    "build_snapshot" : false,
    "lucene_version" : "7.5.0",
    "minimum_wire_compatibility_version" : "5.6.0",
    "minimum_index_compatibility_version" : "5.0.0"
  },
  "tagline" : "You Know, for Search"
}`

ingimar@Ingimar-HP ~ $ curl http://127.0.0.1:9200/_cat/health
 