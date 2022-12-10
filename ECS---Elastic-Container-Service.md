SSH
---

https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html#install-plugin-macos

```bash
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac/sessionmanager-bundle.zip" -o "sessionmanager-bundle.zip"
unzip sessionmanager-bundle.zip
sudo ./sessionmanager-bundle/install -i /usr/local/sessionmanagerplugin -b /usr/local/bin/session-manager-plugin
```

```bash
CLUSTER=platform-cluster
TASK_ID=???
CONTAINER_NAME=???
AWS_PROFILE=???

aws ecs execute-command  \
    --region us-east-1 \
    --cluster $CLUSTER \
    --task $TASK_ID \
    --container $CONTAINER_NAME \
    --command "/bin/bash" \
    --interactive \
    --profile $AWS_PROFILE
```