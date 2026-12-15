# Daham Danuma AI on Kubernetes

Runs two application replicas on explicitly labeled worker nodes. Argo CD watches
the `k8s/` directory in Git and automatically syncs changes, repairs drift, and
prunes application resources removed from Git.

## 1. Configure the application

Before deploying, edit:

- `k8s/deployment.yaml`: replace `daham-danuma-ai:latest` with the full registry
  image name and tag, for example `YOUR_DOCKERHUB_USER/daham-danuma-ai:1.0.0`.
  The image must be accessible from the worker node's container runtime.
- `k8s/deployment.yaml`: change `containerPort: 8000` to the application's actual
  listening port. The app must listen on `0.0.0.0`, not only localhost. The
  Service and probes reference the named port and follow this change.
- `argocd/application.yaml`: set `repoURL` to your Git repository and
  `targetRevision` to its branch (currently `main`).

CPU/memory values are starting estimates; adjust them to the application's needs.
TCP startup/readiness probes check that the port accepts connections. Replace
them with HTTP probes once the application's health endpoint is known. Add any
required environment variables or Secret references before deployment; do not
commit secret values to Git.

For a private container registry, create an image pull Secret in the
`daham-danuma-ai` namespace and add `imagePullSecrets` under the Deployment's
`spec.template.spec`. For a private Git repository, configure repository
credentials in Argo CD before creating the Application.

## 2. Select the worker node

Use a Kubernetes context with cluster administrator access for the Argo CD
installation. Check the current context and choose your worker's actual name:

```sh
kubectl config current-context
kubectl get nodes -o wide
kubectl label node <WORKER_NODE_NAME> workload=daham-danuma-ai --overwrite
```

Label only the intended worker node to put both replicas on that node. You can
label multiple workers to allow scheduling across them; placement is then decided
by the scheduler. Pods remain Pending until an eligible node has enough capacity.
Custom node taints may require matching tolerations. Both replicas on one node
will be unavailable if that node fails.

The Deployment maintains two desired replicas. Rolling updates use no surge pods
and may temporarily leave only one ready replica while replacing the other.

## 3. Install Argo CD

Skip this step if Argo CD is already installed in the `argocd` namespace.
The install references the upstream `stable` channel and requires network access.
For repeatable installs, replace `stable` in `argocd/install/kustomization.yaml`
with a tested Argo CD release tag.

```sh
kubectl apply --server-side -k argocd/install
kubectl wait --for=condition=Established crd/applications.argoproj.io --timeout=120s
kubectl rollout status deployment/argocd-server -n argocd --timeout=300s
kubectl rollout status deployment/argocd-repo-server -n argocd --timeout=300s
kubectl rollout status statefulset/argocd-application-controller -n argocd --timeout=300s
```

To open the UI, keep this command running and visit https://localhost:8080:

```sh
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

The default installation uses a self-signed certificate. Log in as `admin` using
the initial password from this command, then change it in Argo CD:

```sh
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 --decode
```

## 4. Deploy through Argo CD

Commit and push these files to the repository and branch configured in
`argocd/application.yaml` first. Argo CD reads Git, not this local directory.

```sh
kubectl apply -f argocd/application.yaml
kubectl get application daham-danuma-ai -n argocd -w
```

Once the Application reports `Synced` and `Healthy`, check the replicas and their
worker placement:

```sh
kubectl rollout status deployment/daham-danuma-ai -n daham-danuma-ai --timeout=300s
kubectl get pods -n daham-danuma-ai -o wide
kubectl get deployment,service -n daham-danuma-ai
```

Access the application locally (the Service is internal to the cluster):

```sh
kubectl port-forward svc/daham-danuma-ai -n daham-danuma-ai 8081:80
```

Open http://localhost:8081. For external access, configure an Ingress or change the
Service type to match your cluster's networking setup.

To release a new image, update its tag/digest in `k8s/deployment.yaml`, commit,
and push. Argo CD will sync the change. Reusing `latest` alone does not trigger a
rollout when an image is pushed.

## Validate manifests locally

```sh
kubectl kustomize k8s
```

For manual deployment without Argo CD, use `kubectl apply -k k8s` after configuring
the image, port, and worker label. Once Argo CD manages the application, make
changes in Git to avoid automatic self-healing reverting manual edits.

References: [Kubernetes node selection](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/),
[Argo CD installation](https://argo-cd.readthedocs.io/en/stable/getting_started/),
[Argo CD automated sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/).
