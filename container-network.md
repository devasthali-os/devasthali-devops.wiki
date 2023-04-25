
- https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/building_running_and_managing_containers/assembly_setting-container-network-modes_building-running-and-managing-containers

```bash
$ podman network ls
NETWORK ID    NAME                           DRIVER
39970d542505  apps_shared_network            bridge
79933a2ec921  podman_compose_shared_network  bridge
d12d8d70c28e  minikube                       bridge
2f259bab93aa  podman                         bridge
```

show exposed ports
--

- https://docs.docker.com/engine/reference/commandline/network_inspect/

```bash
podman inspect --format='{{.Config.ExposedPorts}}' retail-frontend
map[3000/tcp:{} 3002/tcp:{}]

podman inspect ffeefc3dcd8e | grep tcp
                    "3000/tcp": {},
                    "3002/tcp": {}
```

run on HOST network
---

```bash
docker run -it --net=host --cpus=1 --memory=768m ads
```