# Homework 10 — Kubernetes and Model Serving

Deploy the Homework 5 lead-scoring API to a local `kind` cluster.

## Answers

| Question | Answer |
|---|---|
| 1. Container `conversion_probability` | `0.770` |
| 2. kind / kubectl versions | Record locally (not graded MC). This machine: `kubectl` Client Version `v1.36.1` (`kind` not installed here) |
| 3. Smallest deployable unit | `Pod` |
| 4. Default `kubernetes` service type | `ClusterIP` |
| 5. Load local image into kind | `kind load docker-image` |
| 6. Container port | `9696` |
| 7. Service selector | `app: subscription` |
| 8. HPA `maxReplicas` | `3` |

Q1 was verified with the frozen `pipeline.bin` + `q6_test.py` lead record:

```text
{'conversion_probability': 0.769799, 'conversion': True}
```

## Reproduce

```bash
# from the official course tree, or copy 05-deployment next to this folder
cd ../05-deployment   # or cohorts/2026/homework/05-deployment
docker build -t zoomcamp-model:2026-hw10 .
docker run --rm -p 9696:9696 zoomcamp-model:2026-hw10
# elsewhere:
python q6_test.py

kind create cluster --name mlzoomcamp-2026
kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026

cd ../10-kubernetes
kubectl apply -f deployment.yaml --context kind-mlzoomcamp-2026
kubectl apply -f service.yaml --context kind-mlzoomcamp-2026
kubectl apply -f hpa.yaml --context kind-mlzoomcamp-2026
kubectl port-forward service/subscription 9696:80 --context kind-mlzoomcamp-2026
```

When finished:

```bash
kind delete cluster --name mlzoomcamp-2026
```
