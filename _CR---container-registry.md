Create repo
---


https://docs.aws.amazon.com/cli/latest/reference/ecr/create-repository.html
```bash
aws ecr create-repository --repository-name retailstore-rest --profile lamatola_sandbox --region us-east-1
```


tag/ untag
---
```bash
ACCOUNT_ID=
IMAGE=retail-front
podman tag retail-frontend $ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/$IMAGE:0.0.1-SNAPSHOT
podman rmi $ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/$IMAGE:0.0.1-SNAPSHOT
```

push
--

- https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html

```bash
PROFILE=
ACCOUNT_ID=
aws ecr get-login-password --region us-east-1 --profile $PROFILE | podman login --username AWS --password-stdin $ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com
podman push $ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/$IMAGE:0.0.1-SNAPSHOT

```