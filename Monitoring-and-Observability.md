Graphite
---------
```bash
docker pull graphiteapp/graphite-statsd
docker run -d --name graphite-server -p 80:80 -p 2003-2004:2003-2004 -p 2023-2024:2023-2024 -p 8125:8125/udp -p 8126:8126 graphiteapp/graphite-statsd
```

Prometheus
-------------

```bash
docker network create grafana-prometheus
docker pull prom/prometheus
```

```bash
$ podman image ls
REPOSITORY                                                        TAG                 IMAGE ID      CREATED       SIZE
docker.io/library/redis                                           latest              0256c63af7db  8 days ago    121 MB
docker.io/library/postgres                                        latest              a505c4821c4c  8 days ago    387 MB
docker.io/prom/prometheus                                         latest              932c2dbe7d3e  9 days ago    233 MB
docker.io/cockroachdb/cockroach                                   latest              d5f18b8e45b9  3 weeks ago   481 MB
```


```bash
## --net=host
## with container network alias
podman run --rm --name prometheus-container --network grafana-prometheus --network-alias prometheus-network --publish 9090:9090 --volume ./prometheus/lamatola-prometheus.yaml:/etc/prometheus/prometheus.yml --detach prom/prometheus

## alternative
podman run -d --name prometheus -p 9090:9090 -v ./prometheus/lamatola-prometheus.yaml:/etc/prometheus/prometheus.yml prom/prometheus --config.file=/etc/prometheus/prometheus.yml
```

```YAML
## lamatola-prometheus.yaml
# my global config
global:
  scrape_interval:     15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'prometheus'
    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.
    static_configs:
    - targets: ['127.0.0.1:9090']

  - job_name: 'spring-actuator'
    metrics_path: '/actuator/prometheus'
    scrape_interval: 5s
    static_configs:
    - targets: ['localhost:8080']
```

SSH the prometheus `podman exec -it 0b33fd4fc322 sh`.

Grafana
-------

```bash
podman pull grafana/grafana
## run with a network
podman run --rm --name grafana-container --network grafana-prometheus --network-alias grafana-network --publish 3000:3000 --detach grafana/grafana

## alternative to run default network
podman run -d --name grafana -p 3000:3000 grafana/grafana
```

verify both containers are running

```bash
podman ps -a
CONTAINER ID  IMAGE                             COMMAND               CREATED         STATUS                     PORTS                   NAMES
0b33fd4fc322  docker.io/prom/prometheus:latest  --config.file=/et...  15 hours ago  Up 15 hours ago          0.0.0.0:9090->9090/tcp  prometheus-container
32b91b847014  docker.io/grafana/grafana:latest                        15 hours ago  Up 15 hours ago          0.0.0.0:3000->3000/tcp  grafana-container
```

Verify prometheus at http://0.0.0.0:9090/ and grafana at http://0.0.0.0:3000

Run application
---

Run Java app that exposes metrics: https://github.com/prayagupa/retailstore-rest and verify metrics at http://0.0.0.0:9090/targets

```
http_server_requests_seconds_count ## the total number of requests your application received at this endpoint
method_timed_seconds_sum ##
```

Add Prometheus (`http://prometheus-container:9090`) to grafana at http://0.0.0.0:3000/datasources/new

Articles
--------

- https://www.asserts.ai/blog/monitoring-springboot-applications-with-asserts/
- https://autsoft.net/defining-custom-metrics-in-a-spring-boot-application-using-micrometer/
- https://tanzu.vmware.com/developer/guides/spring-prometheus/
- https://www.tutorialworks.com/spring-boot-prometheus-micrometer/
- https://tomgregory.com/monitoring-a-spring-boot-application-part-2-prometheus/
- https://github.com/sonus21/monitoring/blob/master/src/main/java/com/gitbub/sonus21/monitoring/profiler/ControllerProfiler.java

the-anatomy-of-a-promql-query
----
- https://promlabs.com/blog/2020/06/18/the-anatomy-of-a-promql-query/
- https://satyanash.net/software/2021/01/04/understanding-prometheus-range-vectors.html

Query
-----


Instant Metrics example: 
Instant vector = (Given timestamp -> value)

```
http_server_requests_seconds_count{exception="None",method="POST",outcome="SUCCESS",status="200",uri="/v1/namespace/operation",} 333624.0
http_server_requests_seconds_sum{exception="None",method="POST",outcome="SUCCESS",status="200",uri="/v1/namespace/operation",} 7652.499224916
```

Count graph
------------

```prometheus
http_server_requests_seconds_count{status="200",uri="/v1/namespace/operation"}

## Range vector [given timestamp -> multiple values]
## read https://satyanash.net/software/2021/01/04/understanding-prometheus-range-vectors.html

sum by(service) (rate(retailstore_error_4xx_total[1m]))
```

Distribution summary graphs
----

```promql
## show particular quantile grouped by all containers
retailstore_latency_summary{quantile="0.95"}

## show all quantiles grouped by all containers
sum by(quantile) (retailstore_latency_summary)
```

```
http_server_requests_seconds_max{method="POST",status="200", uri="/v1/namespace/operation"}
```
