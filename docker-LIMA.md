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
lima-docker-lima
Successfully created context "lima-docker-lima"

docker context use lima-docker-lima
lima-docker-lima
Current context is now "lima-docker-lima"
```