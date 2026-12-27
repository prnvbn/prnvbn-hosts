# Raspberry Pi cluster

Flux syncs `clusters/prnvbn-pi/` from `main`.

## First setup

Install the age private key that matches `.sops.yaml`. Keep a backup outside Git.

```bash
kubectl --context prnvbn-pi -n flux-system create secret generic sops-age \
  --from-file=keys.agekey="${SOPS_AGE_KEY_FILE:-$HOME/.config/sops/age/keys.txt}"
flux --context prnvbn-pi reconcile kustomization flux-system --with-source
```

## Status

```bash
flux --context prnvbn-pi get kustomizations
kubectl --context prnvbn-pi -n home get deploy,svc,pvc
```
