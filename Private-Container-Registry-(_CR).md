- setup `~/.docker/daemon.js`

```json
{
  "registry-mirrors": ["https://artifactory.lamatola.com"]
}
```

Login
------

```bash
PROFILE=dev
ACCOUNT_ID=12345678
aws ecr get-login --no-include-email --profile $PROFILE --region us-east-1
docker login -u AWS -p <<password>>  https://$ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com
```

Pull image
---

```bash
## public example
docker pull artifactory.lamatola.com/dockerhub-remote/openjdk:11
```


Push a container image
-------------

```bash
## build and tag
SERVICE_REPO=retailstore-rest
LOCAL_SERVICE_VERSION=v1
REMOTE_SERVICE_VERSION=1.0

docker build -t ${SERVICE_REPO}:${LOCAL_SERVICE_VERSION} .
docker tag ${SERVICE_REPO}:${LOCAL_SERVICE_VERSION} ${ACCOUNT_ID}.dkr.ecr.us-east-1.amazonaws.com/${SERVICE_REPO}:${REMOTE_SERVICE_VERSION}
```

```
aws ecr get-login-password --region us-east-1 --profile ${PROFILE} | docker login --username AWS --password-stdin ${ACCOUNT_ID}.dkr.ecr.us-east-1.amazonaws.com

docker push ${ACCOUNT_ID}.dkr.ecr.us-east-1.amazonaws.com/${SERVICE_REPO}:${REMOTE_SERVICE_VERSION}
```