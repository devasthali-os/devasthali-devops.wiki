podman-compose YAML

```yaml
$ cat podman-compose.yml 
version: '3.3'

services:
  volumes:
    cockroach_data:

  local_cockroach:
    image: cockroachdb/cockroach:latest
    volumes:
      - cockroach_data:/cockroach-cockroach-data
    command: start-single-node --insecure
    ports:
      - "26257:26257"
      - "8081:8080"
```

```bash
podman volume inspect forecasting-service_cassandra_data
[
     {
          "Name": "forecasting-service_ cockroach_data",
          "Driver": "local",
          "Mountpoint": "/var/lib/containers/storage/volumes/forecasting-service_cockroach_data/_data",
          "CreatedAt": "2022-04-15T21:52:47.147862108-07:00",
          "Labels": {
               "com.docker.compose.project": "forecasting-service",
               "io.podman.compose.project": "forecasting-service"
          },
          "Scope": "local",
          "Options": {},
          "MountCount": 0,
          "NeedsCopyUp": true
     }
]
```