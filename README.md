This process is documented here: https://kind.sigs.k8s.io/docs/user/ingress

```
kind create cluster --config kind-config.yaml

kubectl apply -f https://kind.sigs.k8s.io/examples/ingress/deploy-ingress-nginx.yaml

# verify nginx pod is running

kubectl apply -f ingress-test.yaml

# verify web deployment pod is running
get pods

curl localhost

# should produce
Hello, world!
Version: 1.0.0
Hostname: web-deployment-758569f947-hq4mp
```
