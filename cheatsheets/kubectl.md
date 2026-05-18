# kubectl Cheatsheet

## Pods

```bash
# List pods
kubectl get pods

# Describe
kubectl describe pod <name>

# Logs
kubectl logs <pod>

# Exec
kubectl exec -it <pod> -- bash
```

## Deployments

```bash
# List
kubectl get deployments

# Scale
kubectl scale deployment <name> --replicas=3
```
