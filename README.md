# wittdennis.kubeadm_upgrade

Ansible role to upgrade nodes of a kubeadm Kubernetes cluster

## Requirements

In order to send drain and (un)cordon commands tasks need to be delegated to a kubernetes control plane. This role assumes you have a `kubernetes_control_plane` group in your inventory.

The role runs `kubeadm upgrade apply` while `kubernetesVersion` in the `kube-system/kubeadm-config` ConfigMap differs from `kubeadm_upgrade_kubernetes_version`, and `kubeadm upgrade node` once it matches. Nothing else may change that version, e.g. `kubeadm init phase upload-config kubeadm` with a newer `kubernetesVersion`, or `apply` never runs.

## Role Variables

```yaml
---
kubeadm_upgrade_kubernetes_version: v1.30.3
kubeadm_upgrade_skip_phases: [] # phases that should be skipped
kubeadm_upgrade_retries: 3 # retries of failed kubeadm and kubectl commands
kubeadm_upgrade_retry_delay: 30 # seconds between retries
kubeadm_upgrade_marker_path: /etc/kubernetes/kubeadm-upgrade-version # holds the version kubeadm last upgraded the node to
```

A node counts as upgraded when its kubelet reports `kubeadm_upgrade_kubernetes_version` and the marker file holds the same version. The marker is written only after `kubeadm upgrade` succeeded, so a node whose kubelet package was replaced without running kubeadm still gets upgraded. Nodes without a marker are upgraded again on the next run; `kubeadm upgrade node` at the current version is safe to repeat.

## Checking whether a node needs an upgrade

`tasks_from: check.yml` sets the fact `kubeadm_upgrade_required` without changing anything, e.g. to skip draining nodes that are already upgraded:

```yaml
- name: Check if node needs upgrade
  ansible.builtin.include_role:
    name: wittdennis.kubeadm_upgrade
    tasks_from: check.yml

- name: Skip upgraded node
  when: not kubeadm_upgrade_required
  ansible.builtin.meta: end_host
```

## Example Playbook

    - hosts: servers
      roles:
         - { role: wittdennis.kubeadm_upgrade }

## License

MIT
