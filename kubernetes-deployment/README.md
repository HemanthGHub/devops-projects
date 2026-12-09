# Kubernetes Deployment on AWS: Deployment, Service, Rolling Update and Rollback

## Objective

Run a website on Kubernetes hosted on AWS, using the Kubernetes **Deployment** and **Service** APIs written as YAML manifests, then practise a **rolling update**, a **failed update** and a **rollback**.

## Architecture

```
Browser ──► EC2 public IP : 30080 (NodePort)
                  │
          Service  website-svc   (selector: app=website)
                  │
          Deployment  website  (3 replicas, nginx alpine)
            ├─ Pod 1 ─┐
            ├─ Pod 2 ─┼─ mount ConfigMap "website-html" as index.html
            └─ Pod 3 ─┘
          k3s (single-node Kubernetes) on Ubuntu 22.04, EC2 t3.micro, us-east-1
```

| Item | Value |
|---|---|
| Cloud | AWS (free tier account), region us-east-1 |
| Compute | EC2 `t3.micro`, Ubuntu 22.04 |
| Kubernetes | k3s v1.37.3+k3s1 (single node) |
| Image | `nginx:1.25-alpine`, updated to `nginx:1.27-alpine` |
| Exposure | Service type NodePort, port 30080 |

I used k3s on one EC2 instance instead of EKS because EKS charges for its control plane by the hour, while k3s runs inside the free tier. The Deployment and Service manifests are standard Kubernetes and work the same on EKS.

## Repository layout

```
kubernetes-deployment-aws/
├── README.md
├── manifests/
│   ├── configmap.yaml     # website HTML (index.html)
│   ├── deployment.yaml    # Deployment API, 3 replicas, RollingUpdate
│   └── service.yaml       # Service API, NodePort 30080
└── screenshots/           # proof of each step
```

Note: account ID, IP addresses, instance and security group IDs are blacked out in the screenshots.

---

## Step 1: Launch the EC2 instance

- AWS Console → EC2 → Launch instance.
- Name `k8s-lab`, Ubuntu 22.04, type `t3.micro` (free tier eligible), 20 GB storage, public IP enabled.
- Used a subnet in `us-east-1a` of the default VPC (a default subnet had to be created because the VPC had none).

![EC2 instance running](screenshots/01-ec2-instance-running.jpg)
*The instance `k8s-lab` is Running and passed 3/3 status checks.*

## Step 2: Security group

Two inbound rules are open:

| Port | Protocol | Source | Purpose |
|---|---|---|---|
| 22 | TCP | 0.0.0.0/0 | SSH / browser terminal (EC2 Instance Connect) |
| 30080 | TCP | 0.0.0.0/0 | NodePort of the website |

![Security group rules](screenshots/02-security-group-rules.jpg)

> This is fine for a short lab. For anything long-lived, restrict SSH to your own IP.

## Step 3: Install Kubernetes (k3s)

```bash
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile        # swap, because t3.micro has only 1 GB RAM
curl -sfL https://get.k3s.io | sh -
mkdir -p ~/.kube && sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER ~/.kube/config && export KUBECONFIG=~/.kube/config
```

![Swap and k3s install](screenshots/03-swap-and-k3s-install.jpg)

Verify the cluster:

```bash
kubectl get nodes
kubectl version
```

![kubectl get nodes](screenshots/04-kubectl-get-nodes.jpg)
*The node is `Ready` with the `control-plane` role.*

![kubectl version](screenshots/05-kubectl-version.jpg)
*Client and server are both v1.37.3+k3s1. The first line shows a typo (`versions`), and kubectl suggested the right command.*

## Step 4: Write the manifests

The three files live in the `manifests/` folder (created on the server in `~/k8s-website`).

![Manifest files](screenshots/06-manifest-files-ls.jpg)

### Deployment API (`deployment.yaml`)

![deployment.yaml](screenshots/07-deployment-yaml.jpg)

Key points:
- `replicas: 3` keeps three pods running.
- `strategy: RollingUpdate` with `maxUnavailable: 1` and `maxSurge: 1` updates pods gradually, so the site stays up.
- `readinessProbe` stops traffic going to a pod until nginx answers.
- `resources` requests and limits keep the pods small enough for a t3.micro.
- The ConfigMap is mounted at `/usr/share/nginx/html`, so nginx serves our page.

### Service API (`service.yaml`)

![service.yaml](screenshots/08-service-yaml.jpg)

- `type: NodePort` exposes the service on port **30080** of the EC2 instance.
- The `selector: app=website` sends traffic to the Deployment's pods.

## Step 5: Deploy

```bash
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

![kubectl apply](screenshots/09-kubectl-apply.jpg)

```bash
kubectl get deploy,pods,svc -o wide
```

![Deploy, pods and service](screenshots/10-get-deploy-pods-svc.jpg)
*Deployment `3/3` ready on `nginx:1.25-alpine`, three pods Running, and `website-svc` of type NodePort `80:30080/TCP`.*

Open `http://<EC2-public-IP>:30080` in a browser:

![Website v1](screenshots/11-website-v1.jpg)

## Step 6: Rolling update (1.25 → 1.27)

```bash
kubectl set image deployment/website nginx=nginx:1.27-alpine
kubectl rollout status deployment/website
kubectl rollout history deployment/website
kubectl get pods
```

![Rollout status](screenshots/12-rolling-update-status.jpg)
*Pods are replaced one at a time (2 of 3 available while the update runs) until the rollout finishes.*

![Rollout history and pods](screenshots/13-rollout-history-and-pods.jpg)
*Revision 1 (1.25) and revision 2 (1.27) are recorded. The three pods have a new ReplicaSet hash.*

```bash
kubectl describe deployment website | grep -i image
```

![Image is 1.27](screenshots/14-image-nginx-1-27.jpg)

## Step 7: Failed update

An update to an image that does not exist shows what happens when a release goes wrong:

```bash
kubectl set image deployment/website nginx=nginx:9.99-doesnotexist
sleep 15
kubectl get pods
```

![ImagePullBackOff](screenshots/15-failed-update-imagepullbackoff.jpg)

The new pods are stuck in `ImagePullBackOff`, but the two old pods stay `Running`. Kubernetes never took all the working pods down, because of `maxUnavailable: 1` and the readiness probe. The website would still have been served by the old pods.

## Step 8: Rollback

```bash
kubectl rollout undo deployment/website
kubectl rollout status deployment/website
kubectl rollout history deployment/website
```

![Rollback](screenshots/16-rollback-undo-and-history.jpg)

`rollout undo` returned the Deployment to the last good revision. The history now lists revisions 1, 3 and 4. Revision 3 is the bad image, and revision 4 is the restored 1.27 configuration. The old revision 2 is renumbered as 4, because Kubernetes treats a rollback as a new revision.

```bash
kubectl get pods
kubectl describe deployment website | grep -i image
```

![After rollback](screenshots/17-after-rollback-pods-and-image.jpg)
*All three pods are Running again on `nginx:1.27-alpine`.*

### Roll back to a specific revision

```bash
kubectl rollout undo deployment/website --to-revision=1
kubectl describe deployment website | grep -i image
```

![Rollback to revision 1](screenshots/18-rollback-to-revision-1.jpg)
*The image is back to `nginx:1.25-alpine`, the original version.*

## Step 9: Scaling and self-healing (extra)

```bash
kubectl scale deployment website --replicas=5
kubectl get pods
```

![Scale to 5](screenshots/19-scale-to-5-replicas.jpg)
*Two new pods go `Pending` → `ContainerCreating` → `Running`.*

Delete a pod by hand:

```bash
kubectl delete pod <pod-name>
kubectl get pods
```

![Delete a pod](screenshots/20-delete-pod.jpg)

![Self-healing](screenshots/21-self-healing-new-pod.jpg)
*The Deployment immediately creates a replacement pod, so five pods are Running again.*

## Step 10: Cleanup

```bash
kubectl delete -f service.yaml -f deployment.yaml -f configmap.yaml
```

![Cleanup](screenshots/22-cleanup-delete-resources.jpg)

The EC2 instance should then be stopped or terminated so that it does not use free tier hours.

## Command summary

| Task | Command |
|---|---|
| Create / update objects | `kubectl apply -f <file>` |
| Show everything | `kubectl get deploy,pods,svc -o wide` |
| Update the image | `kubectl set image deployment/website nginx=<image>` |
| Watch a rollout | `kubectl rollout status deployment/website` |
| Revision history | `kubectl rollout history deployment/website` |
| Roll back one step | `kubectl rollout undo deployment/website` |
| Roll back to a revision | `kubectl rollout undo deployment/website --to-revision=<n>` |
| Scale | `kubectl scale deployment website --replicas=<n>` |
| Delete | `kubectl delete -f <file>` |

## What I learned

- A **Deployment** manages ReplicaSets and pods, and keeps the desired number running.
- A **Service** gives pods a stable address and, as a NodePort, makes them reachable from outside the cluster.
- **Rolling updates** replace pods gradually, so a bad release does not take the site down.
- Every change is kept as a **revision**, so `rollout undo` can recover in seconds.
- Kubernetes **self-heals**: a deleted pod is recreated automatically.
