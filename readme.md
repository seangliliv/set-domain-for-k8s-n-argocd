## Initial ingress setup 
#### update ingress for easily approach 
```
kubectl get svc -n kube-system #for list service run
```

## add domain for dashboard
#### 1. Make sure with ingress 
```
kubectl get pods -n ingress-nginx
```

#### 2. make cluster issuer and cert-manager 
```
kubectl apply -f cluster-issuer.yml
```
result: clusterissuer.cert-manager.io/letsencrypt-prod created

#### 3. create kubernetes-dashboard-ingress.yml 
```
kubectl apply -f dashboard-ingress.yml  # for apply
kubectl get ingress -n kubernetes-dashboard  #start check ingress controller

```
 
 

### let's start with argocd 

#### 1. start 
```
kubectl get pods -n argocd  #for check it run or not
kubectl apply -f argocd-ingress.yml #for apply
kubectl get certificate -n argocd # check certificate
kubectl get ingress -n argocd
```
 

#### 2. Generate token for access kubernetes dashboard
-start generate token 
```
kubectl -n kubernetes-dashboard create token admin-user --duration=24h
```
