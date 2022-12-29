
```
podman pull prom/prometheus
```

```
$ podman image ls
REPOSITORY                                                        TAG                 IMAGE ID      CREATED       SIZE
docker.io/library/redis                                           latest              0256c63af7db  8 days ago    121 MB
docker.io/library/postgres                                        latest              a505c4821c4c  8 days ago    387 MB
docker.io/prom/prometheus                                         latest              932c2dbe7d3e  9 days ago    233 MB
docker.io/cockroachdb/cockroach                                   latest              d5f18b8e45b9  3 weeks ago   481 MB
```


```bash
podman run -d --name prometheus -p 9090:9090 -v <PATH_TO_prometheus.yml_FILE>:/etc/prometheus/prometheus.yml prom/prometheus --config.file=/etc/prometheus/prometheus.yml
```