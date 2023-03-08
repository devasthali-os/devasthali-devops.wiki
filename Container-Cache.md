[Optimizing builds with cache management](https://docs.docker.com/build/cache/)
----------------

- Once a layer changes, then all downstream layers need to be rebuilt as well. 
Even if they wouldn’t build anything differently, they still need to re-run.
Ex, 
```bash
FROM openjdk:latest

COPY . java_context/
WORKDIR java_context
RUN ./gradlew build

EXPOSE 8080
EXPOSE 9090

CMD ["java", "-jar", "/java_context/build/libs/retailstore.jar"]
```
- Because a change causes a rebuild for steps that follow, try to make expensive steps appear near the beginning of the `Dockerfile`. 
- Keep layers small, Don’t include unnecessary files: Running a command like `COPY . /src_context` will COPY your entire [build context](https://docs.docker.com/build/building/context/) into the image. If you’ve got `logs`, package manager artifacts, or even previous build results in your current directory, those will also be copied over.
- create a [.dockerignore file](https://docs.docker.com/engine/reference/builder/#dockerignore-file), and use that to specify which files and directories to exclude from the build context.

- If you’re sick of re-downloading all external dependencies every time there’s a change to one of them, the [cache mount](https://github.com/moby/buildkit/blob/master/frontend/dockerfile/docs/syntax.md#run---mounttypecache) can help you save time in the future.

Inside of your `Dockerfile`, add a `mount` flag, specifying which directories should be cached during the step.

https://github.com/moby/buildkit/blob/master/frontend/dockerfile/docs/reference.md#mount-types

Example:

```bash
FROM gradle:7.3-jdk11 as builder

RUN --mount=type=cache,target=/var/cache/apt \
    --mount=type=cache,target=/var/cache/apt \
    --mount=type=secret,id=aws,target=/root/.aws/credentials
```

Using the explicit `cache` with the `--mount=?` flag keeps the contents of the `target=?` directory preserved between builds. 
When this layer needs to be rebuilt, then it’ll use the apt cache in `/var/cache/apt`.

- Minimize the number of layers, Use an appropriate base image
- Use multi-stage builds
- Combine commands together wherever possible.


See: 
- https://docs.docker.com/build/buildkit/#getting-started
- https://stackoverflow.com/a/59022743/432903
- https://testdriven.io/blog/faster-ci-builds-with-docker-cache/
- https://github.com/search?q=mount%3Dtype%3Dcache+gradle+language%3ADockerfile&type=code&l=Dockerfile

- https://docs.docker.com/build/cache/
- https://docs.docker.com/build/cache/backends/local/
- https://docs.docker.com/build/cache/backends/gha/
- [Cache storage backends](https://docs.docker.com/build/cache/backends/)