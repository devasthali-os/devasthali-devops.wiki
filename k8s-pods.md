```bash
kubectl get pods --namespace TEST | grep Evicted | awk '{print $1}' | xargs kubectl delete pod --namespace TEST

kubectl exec -it worker-6b9b79464d-2475q  bash --namespace test
```