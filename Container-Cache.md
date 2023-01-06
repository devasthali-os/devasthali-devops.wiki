If you’re sick of re-downloading all external dependencies every time there’s a change to one of them, the [cache mount](https://github.com/moby/buildkit/blob/master/frontend/dockerfile/docs/syntax.md#run---mounttypecache) can help you save time in the future.

Inside of your `Dockerfile`, add a `mount` flag, specifying which directories should be cached during the step.

https://github.com/moby/buildkit/blob/master/frontend/dockerfile/docs/reference.md#mount-types

Example:

```bash
FROM gradle:7.3-jdk11 as builder

RUN --mount=type=cache,target=/var/cache/apt \
    --mount=type=cache,target=/var/cache/apt \
    --mount=type=secret,id=aws,target=/root/.aws/credentials
```

See: 
- https://docs.docker.com/build/buildkit/#getting-started
- https://stackoverflow.com/a/59022743/432903
- https://testdriven.io/blog/faster-ci-builds-with-docker-cache/
- https://github.com/search?q=mount%3Dtype%3Dcache+gradle+language%3ADockerfile&type=code&l=Dockerfile