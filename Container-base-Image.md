
run container on host network space:
https://docs.docker.com/network/host/
```
podman run -it --network host retailstore-rest
```

```bash
RUN sed -i -e 's/https:/http:/' /etc/apk/repositories
```