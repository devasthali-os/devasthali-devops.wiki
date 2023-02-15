```
kubectl config get-contexts

kubectl config use-context my-context-name
```


SelfLink
--

```
selfLink was empty, can't make reference
```

The SelfLink field in every Kubernetes object contains a URL representing the given object but doesn't offer any new information. At the same time, its creation and maintenance impacts performance.
https://www.weave.works/blog/what-you-should-know-about-kubernetes-1-20

https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/