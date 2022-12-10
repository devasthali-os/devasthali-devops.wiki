
```bash
$ podman network ls
NETWORK ID    NAME                           DRIVER
39970d542505  apps_shared_network            bridge
79933a2ec921  podman_compose_shared_network  bridge
d12d8d70c28e  minikube                       bridge
2f259bab93aa  podman                         bridge
```

show exposed ports
```bash
podman inspect --format='{{.Config.ExposedPorts}}' retail-frontend
map[3000/tcp:{} 3002/tcp:{}]
```