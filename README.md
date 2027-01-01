# prnvbn-hosts

## prnvbn-r001

<details>

<summary>First setup</summary>

```bash
brew install ansible sops age
# need to this when the LAN interface isn't already using 10.0.0.1
ansible-playbook playbooks/prnvbn-r001.yml -e ansible_host=192.168.1.1 --ask-pass
```

</details>

```bash
ansible-playbook playbooks/prnvbn-r001.yml
```

## prnvbn-pi

<details>

<summary>First setup</summary>

```bash
brew install ansible kubectl fluxcd/tap/flux sops age
ansible-playbook playbooks/prnvbn-pi.yml --ask-become-pass
ansible-playbook playbooks/kubeconfig.yml --ask-become-pass
kubectl --context prnvbn-pi get nodes
```

</details>

```bash
ansible-playbook playbooks/prnvbn-pi.yml --ask-become-pass
```
