```bash
brew install lima docker

curl -sSLo docker-lima.yaml https://raw.githubusercontent.com/carlosonunez/bash-dotfiles/main/lima_machine.yaml

limactl start docker-lima.yaml --tty=false

export DOCKER_HOST="unix://$HOME/.lima/docker.sock"
```

also see
https://github.com/abiosoft/colima