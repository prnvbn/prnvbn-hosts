# Raspberry Pi cluster

On a new cluster, run the playbook once from the repo root to bootstrap `flux-system/` and create `sops-age`.

```bash
ansible-playbook playbooks/prnvbn-pi.yml --ask-become-pass
```

Flux then syncs `clusters/prnvbn-pi/`, including `flux-system/`, from `main`.
