# Workbench GitOps

Deploy Data Science Pipelines Application (DSPA) and Jupyter Notebook workbench on OpenShift with OpenDataHub/RHOAI.

## Structure

```
workbench-gitops/
├── dspa/                    # DSPA resources (apply first)
│   ├── kustomization.yaml
│   ├── namespace.yaml
│   ├── s3-secret.yaml
│   └── dspa.yaml
└── notebook/                # Notebook resources (apply second)
    ├── kustomization.yaml
    ├── storage.yaml
    └── nb.yaml
```

## Configuration

Both kustomizations have configurable values at the top of their `kustomization.yaml`:

| Parameter | Location | Default | Description |
|-----------|----------|---------|-------------|
| `namespace` | Both | `pipeline` | Target namespace for all resources |
| `WORKBENCH_NAME` | `notebook/` | `demo` | Name for the workbench and related resources |

## Deployment

### Step 1: Deploy DSPA

```bash
# Apply DSPA resources
kustomize build dspa/ | kubectl apply -f -

# Wait for DSPA to be ready
kubectl wait --for=condition=Ready dspa/dspa -n pipeline --timeout=300s
```

### Step 2: Deploy Notebook

```bash
# Apply Notebook resources (after DSPA is ready)
kustomize build notebook/ | kubectl apply -f -
```

### One-liner with wait

```bash
kustomize build dspa/ | kubectl apply -f - && \
kubectl wait --for=condition=Ready dspa/dspa -n pipeline --timeout=300s && \
kustomize build notebook/ | kubectl apply -f -
```

## Accessing the Workbench

Once all resources are deployed and ready, access the Jupyter notebook at:

```
https://<GATEWAY_URL>/notebook/pipeline/demo/lab
```

To get the gateway URL:

```bash
# Get the gateway URL
oc get route -n openshift-ingress
```

The URL pattern is: `https://<GATEWAY_URL>/notebook/<NAMESPACE>/<WORKBENCH_NAME>/lab`

## Cleanup

```bash
# Delete notebook resources
kustomize build notebook/ | kubectl delete -f -

# Delete DSPA resources
kustomize build dspa/ | kubectl delete -f -
```

## Customizing for Different Environments

To deploy to a different namespace or with a different workbench name:

```bash
# Using kustomize edit
cd notebook/
kustomize edit set namespace my-namespace

# Or create an overlay
mkdir -p overlays/dev
cat > overlays/dev/kustomization.yaml << EOF
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../notebook
namespace: dev-namespace
configMapGenerator:
  - name: workbench-config
    behavior: replace
    literals:
      - WORKBENCH_NAME=dev-workbench
    options:
      disableNameSuffixHash: true
EOF
```
