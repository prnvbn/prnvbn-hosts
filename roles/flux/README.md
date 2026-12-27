# Flux

This role installs Flux and configures Git sync if the root Kustomization is missing.
It creates `flux-system/sops-age` only if absent, using the local private key
specified by `flux_age_key_file` in [inventory.yml](../../inventory.yml).
