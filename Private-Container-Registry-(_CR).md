- setup `~/.docker/daemon.js`

```json
{
  "registry-mirrors": ["https://artifactory.lamatola.com"]
}
```

- Verify
```bash
docker pull artifactory.lamatola.com/dockerhub-remote/openjdk:11
```

