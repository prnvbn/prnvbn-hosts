# prnvbn-hosts

Ansible sets up K3s and Flux on the Raspberry Pi.

```bash
brew install ansible kubectl fluxcd/tap/flux sops age
ansible-playbook playbooks/prnvbn-pi.yml --ask-become-pass
ansible-playbook playbooks/kubeconfig.yml --ask-become-pass
kubectl --context prnvbn-pi get nodes
```

On a new cluster, [install the age key and verify Flux](clusters/README.md).
