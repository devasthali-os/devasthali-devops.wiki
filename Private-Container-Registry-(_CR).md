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


Push a container image
-------------

```bash
docker tag retailstore-rest:v1 ???.dkr.ecr.us-east-1.amazonaws.com/SERVICE_REPO:???-SNAPSHOT
## aws ecr get-login --no-include-email --profile ???-dev --region us-east-1
## docker login -u AWS -p <<password>>  https://???.dkr.ecr.us-east-1.amazonaws.com
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ???.dkr.ecr.us-east-1.amazonaws.com

docker push <aws_account_id>.dkr.ecr.us-east-1.amazonaws.com/SERVICE_REPO:???-SNAPSHOT
```