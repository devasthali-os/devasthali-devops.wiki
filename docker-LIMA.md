```bash
brew install lima docker

## @see https://github.com/lima-vm/lima/tree/master/examples
## @see https://blog.carlosnunez.me/post/docker-desktop-alternative-for-mac/
curl -sSLo docker-lima.yaml https://raw.githubusercontent.com/lima-vm/lima/master/examples/docker.yaml

limactl start docker-lima.yaml --tty=false

export DOCKER_HOST="unix://$HOME/.lima/docker.sock"
```

also see https://github.com/abiosoft/colima


using docker lima

```bash
docker context create lima-docker-lima --docker "host=unix://$HOME/.lima/docker-lima/sock/docker.sock"
docker context use lima-docker-lima
```


```
$ limactl  list
NAME           STATUS     SSH                VMTYPE    ARCH      CPUS    MEMORY    DISK      DIR
docker-lima    Running    127.0.0.1:62426    qemu      x86_64    4       4GiB      100GiB    ~/.lima/docker-lima
```