# Configure Custom Domains for Kubernetes Dashboard & Argo CD

This repository demonstrates how to expose Kubernetes Dashboard and Argo CD through custom domain names using Kubernetes Ingress, NGINX Ingress Controller, and cert-manager with Let's Encrypt SSL/TLS certificates.

The goal is to provide secure HTTPS access to Kubernetes management interfaces without relying on direct NodePort or port-forwarding access.

## Architecture

```text
                 Internet
                    |
                    |
              Custom Domains
                    |
          +---------+---------+
          |                   |
     Argo CD Domain     Dashboard Domain
          |                   |
          +---------+---------+
                    |
             NGINX Ingress
               Controller
                    |
          +---------+---------+
          |                   |
       Argo CD           Kubernetes
       Service            Dashboard
          |                   |
          +---------+---------+
                    |
              Kubernetes
                 Cluster

       SSL/TLS Certificates
              |
          cert-manager
              |
          Let's Encrypt
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Kubernetes | Container orchestration platform |
| NGINX Ingress Controller | External HTTP/HTTPS routing |
| cert-manager | Automatic TLS certificate management |
| Let's Encrypt | Free SSL/TLS certificates |
| Argo CD | GitOps continuous delivery |
| Kubernetes Dashboard | Kubernetes cluster management UI |

## Project Structure

```text
set-domain-for-k8s-n-argocd/
│
├── cluster-issuer/
│   └── cluster-issuer.yml
│
├── domain/
│   ├── argocd-ingress.yml
│   └── kubernetes-dashboard-ingress.yml
│
└── readme.md
```

## Prerequisites

Before starting, make sure you have:

- A running Kubernetes cluster.
- `kubectl` installed and configured.
- NGINX Ingress Controller installed.
- cert-manager installed in your cluster.
- Kubernetes Dashboard installed.
- Argo CD installed.
- Domain names with access to manage DNS records.
- Public IP address pointing to your NGINX Ingress Controller.

## 1. Verify Kubernetes Services

Check the Kubernetes services:

```bash
kubectl get svc -A
```

Check whether the NGINX Ingress Controller is running:

```bash
kubectl get pods -n ingress-nginx
```

Check cert-manager:

```bash
kubectl get pods -n cert-manager
```

## 2. Configure DNS Records

Create DNS records with your domain provider.

Example:

| Type | Name | Value |
|---|---|---|
| A | argocd | YOUR_PUBLIC_IP |
| A | kubernetes-dashboard | YOUR_PUBLIC_IP |

Replace `YOUR_PUBLIC_IP` with the public IP address of your Ingress Controller.

Your domains will look like:

```text
argocd.yourdomain.com
kubernetes-dashboard.yourdomain.com
```

Verify DNS resolution:

```bash
nslookup argocd.yourdomain.com
nslookup kubernetes-dashboard.yourdomain.com
```

## 3. Configure Let's Encrypt ClusterIssuer

The ClusterIssuer allows cert-manager to request and manage TLS certificates using Let's Encrypt.

Configuration file:

```text
cluster-issuer/cluster-issuer.yml
```

Before applying, update the email address in the YAML file:

```yaml
email: your-email@example.com
```

Apply the configuration:

```bash
kubectl apply -f cluster-issuer/cluster-issuer.yml
```

Verify ClusterIssuer:

```bash
kubectl get clusterissuer
```

Expected result:

```text
NAME              READY
letsencrypt-prod  True
```

## 4. Configure Kubernetes Dashboard Ingress

Configuration file:

```text
domain/kubernetes-dashboard-ingress.yml
```

This configuration exposes the Kubernetes Dashboard through an HTTPS domain.

Apply the Ingress:

```bash
kubectl apply -f domain/kubernetes-dashboard-ingress.yml
```

Verify Ingress:

```bash
kubectl get ingress -n kubernetes-dashboard
```

Check TLS certificate:

```bash
kubectl get certificate -n kubernetes-dashboard
```

Check certificate details:

```bash
kubectl describe certificate dashboard-tls -n kubernetes-dashboard
```

Access the dashboard:

```text
https://kubernetes-dashboard.yourdomain.com
```

## 5. Configure Argo CD Ingress

Configuration file:

```text
domain/argocd-ingress.yml
```

This configuration exposes the Argo CD server through an HTTPS domain.

Apply the Ingress:

```bash
kubectl apply -f domain/argocd-ingress.yml
```

Verify Ingress:

```bash
kubectl get ingress -n argocd
```

Check TLS certificate:

```bash
kubectl get certificate -n argocd
```

Check certificate details:

```bash
kubectl describe certificate argocd-tls -n argocd
```

Access Argo CD:

```text
https://argocd.yourdomain.com
```

## 6. Generate Kubernetes Dashboard Access Token

To authenticate with Kubernetes Dashboard, generate a token for the configured ServiceAccount.

```bash
kubectl -n kubernetes-dashboard create token admin-user --duration=24h
```

Copy the generated token and use it to authenticate through the Dashboard login page.

**Security Note:** The token above is temporary. Avoid exposing it in screenshots, Git repositories, or public documentation. Also, ensure the ServiceAccount has only the permissions it requires.

## 7. Verify Deployment

Run the following commands to verify the configuration.

Check Ingress resources:

```bash
kubectl get ingress -A
```

Check certificates:

```bash
kubectl get certificates -A
```

Check certificate requests:

```bash
kubectl get certificaterequests -A
```

Check cert-manager challenges:

```bash
kubectl get challenges -A
```

Check ClusterIssuer:

```bash
kubectl get clusterissuer
```

Check Ingress Controller:

```bash
kubectl get pods -n ingress-nginx
```

## Troubleshooting

### 1. Certificate is not ready

Check certificate status:

```bash
kubectl describe certificate -A
```

Check certificate requests:

```bash
kubectl get certificaterequests -A
```

Check ACME challenges:

```bash
kubectl get challenges -A
```

Common causes:

- Incorrect DNS configuration.
- Port 80 is not publicly accessible for HTTP-01 validation.
- NGINX Ingress Controller is not running.
- Incorrect ClusterIssuer configuration.
- Let's Encrypt validation failure.

### 2. Ingress returns 404 or 502

Check Ingress:

```bash
kubectl describe ingress -n argocd
```

Check services:

```bash
kubectl get svc -n argocd
kubectl get svc -n kubernetes-dashboard
```

Check endpoints:

```bash
kubectl get endpoints -n argocd
kubectl get endpoints -n kubernetes-dashboard
```

### 3. Check NGINX Ingress Logs

```bash
kubectl logs -n ingress-nginx \
  deployment/ingress-nginx-controller
```

## Important Security Considerations

- Use HTTPS for all externally accessible management interfaces.
- Restrict access to Kubernetes Dashboard and Argo CD.
- Avoid exposing Kubernetes API endpoints publicly.
- Use strong authentication credentials.
- Apply RBAC with least-privilege permissions.
- Keep Kubernetes, cert-manager, and Ingress Controller updated.
- Never commit private keys, access tokens, or credentials to GitHub.

## References

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [NGINX Ingress Controller](https://kubernetes.github.io/ingress-nginx/)
- [cert-manager Documentation](https://cert-manager.io/docs/)
- [Let's Encrypt](https://letsencrypt.org/docs/)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/)
- [Kubernetes Dashboard](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/)

---
