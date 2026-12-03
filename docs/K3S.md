# k3s: the homelab's Kubernetes cluster

**Kubernetes** runs apps in containers across several machines: it starts them, restarts them if they crash, spreads
web traffic across them, and adds or removes copies as needed. **k3s** is a small, complete version of Kubernetes
that fits on modest VMs like these.

This guide explains how the cluster is laid out, how UAT and PRD are kept apart, and how to install, check and look
after it.

## Contents

- [Words you'll see](#words-youll-see)
- [The cluster at a glance](#the-cluster-at-a-glance)
- [How UAT and PRD are kept apart](#how-uat-and-prd-are-kept-apart)
- [Install or update the cluster](#install-or-update-the-cluster)
- [Check that it works](#check-that-it-works)
- [Renaming a node](#renaming-a-node)
- [Stopping and starting k3s](#stopping-and-starting-k3s)
- [If k3s doesn't start on master01](#if-k3s-doesnt-start-on-master01)

## Words you'll see

| Word | Meaning |
|---|---|
| **Node** | One machine in the cluster: master01, k8s01 or k8s02 |
| **Server / control plane** | The "brain" that decides what runs where. Here: master01 |
| **Agent / worker** | A node that runs the app containers. Here: k8s01 and k8s02 |
| **Pod** | One running copy of an app (one or more containers) |
| **Namespace** | A separate area of the cluster. Each app gets `<app>-uat` and `<app>-prd` |
| **Label** | A tag on an object, e.g. "this namespace is UAT", that other rules can match on |
| **kubectl** | The command-line tool for talking to Kubernetes |
| **API server** | The part of the control plane that `kubectl` and everything else talks to |

## The cluster at a glance

| Node | Role | IP |
|---|---|---|
| master01 | k3s **server** (control plane). Tainted: runs no app pods | 192.168.0.110 |
| k8s01 | k3s **agent**: UAT and PRD apps | 192.168.0.111 |
| k8s02 | k3s **agent**: UAT and PRD apps | 192.168.0.112 |

- **Version:** `v1.37.2+k3s1`, downloaded from the official GitHub release and checked against a pinned SHA-256. The
  usual `get.k3s.io` install script isn't used on purpose: it's a script fetched from the internet that could change
  at any time.
- **Node names** are fixed to the names in the inventory (`node-name` in `/etc/rancher/k3s/config.yaml`).
- **Included with k3s:** Traefik (lets web traffic in), Klipper-lb (gives Services an address), metrics-server
  (measures CPU, needed for autoscaling), CoreDNS (lets pods find each other by name), Flannel (the network between
  nodes) and local-path storage. k3s runs containers with its own containerd: Docker isn't needed.

## How UAT and PRD are kept apart

UAT and PRD share the same two workers (k8s01 and k8s02). They are separated by **namespace and credentials**, not by
node. Four layers, each one backing up the others:

**1. A namespace per environment.** Every app gets `<app>-uat` and `<app>-prd`
([`onboard-app.sh`](../scripts/onboard-app.sh)), each labelled with its app and environment
(`homelab.zulhardy/app`, `homelab.zulhardy/env`). The admission policy in
[`app-platform.yaml`](../ansible/files/k8s/app-platform.yaml) only lets `app-onboarder` create namespaces named
`<app>-uat` / `<app>-prd` with matching labels.

**2. Separate credentials.** The UAT deploy account can only change `<app>-uat`, the PRD one only `<app>-prd`, and
OpenBao only gives PRD credentials to approved jobs ([AUTOMATION.md](AUTOMATION.md)).

**3. At least two pods per app.** Every app runs at least 2 pods. Where they land is up to the app's own manifests
(in devops-projects). To survive losing a worker, an app can ask for its pods to be spread across nodes, for
example:

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    labelSelector: { matchLabels: { app: <app> } }
```

**4. Separate addresses.** Traefik answers on both workers (192.168.0.112 and 192.168.0.111). Each environment gets
its own host name, set by the app's Ingress in devops-projects. ([nip.io](https://nip.io) turns a name into the IP
address inside it, so no DNS setup is needed.)

master01 carries a `node-role.kubernetes.io/control-plane:NoSchedule` taint (set in `k3s.yml`), so no app pods land
on it. System pods that tolerate the taint (such as CoreDNS or Traefik) may still run there.

## Install or update the cluster

Normally the homelab pipeline does this after an approved merge. To do it by hand:

🖥️ **On master01:**

```bash
cd ~/homelab-V2 && git pull
eval "$(ssh-agent -s)" && ssh-add          # only if your SSH key isn't loaded in this terminal yet
cd ansible
ansible-playbook playbooks/base.yml playbooks/k3s.yml -K
```

`-K` makes Ansible ask for your sudo password.

The playbook stops by itself if the UFW firewall is on (Debian has no firewall enabled by default) or the `vxlan` kernel module is missing, so nothing is opened
or changed without you deciding.

✅ It ends with a `PLAY RECAP` where every VM shows `failed=0`.

## Check that it works

🖥️ **On master01:**

```bash
kubectl get nodes
```

✅ master01, k8s01 and k8s02 are all `Ready`; master01 has the role `control-plane`.

```bash
kubectl get pods -A -o wide
```

✅ Each app's pods in `*-uat` and `*-prd` are spread over k8s01 and k8s02 (none on master01).

```bash
kubectl top nodes
```

✅ It shows CPU and memory for each node. (If it says "metrics not available", wait a minute: metrics-server is
still starting.)

⚠️ `~/.kube/config` on master01 is a **cluster-admin** credential: whoever has it controls the whole cluster. Only your
admin user (`k3s_admin_user` in `group_vars/all.yml`) can read it. Never copy it into the repo.

## Renaming a node

Kubernetes knows each node by its name. If a node is renamed (its name in the inventory changes), it joins the
cluster as a **new** node, and the old entry stays behind as `NotReady`. Pods on the old entry only move once it's
removed. Removing it is a deletion, so it's always done by you, not by the pipeline.

🖥️ **On master01:**

**Step 1:** Find the old names.

```bash
kubectl get nodes
```

✅ The old names show `NotReady`.

**Step 2:** Delete only the **old** name(s). Never master01, k8s01 or k8s02.

```bash
kubectl delete node <old-name>
```

**Step 3:** Remove the old node's password entry too.

```bash
kubectl -n kube-system get secrets | grep node-password   # lists <name>.node-password.k3s entries
kubectl -n kube-system delete secret <old-name>.node-password.k3s
```

## Stopping and starting k3s

| VM | Service | Stop / start |
|---|---|---|
| master01 | `k3s` | `sudo systemctl stop k3s` / `sudo systemctl start k3s` |
| k8s01, k8s02 | `k3s-agent` | `sudo systemctl stop k3s-agent` / `sudo systemctl start k3s-agent` |

Stopping `k3s` on master01 stops the control plane: the apps keep running on k8s01 and k8s02, but nothing can be changed
or rescheduled until it's back.

## If k3s doesn't start on master01

**Step 1:** Look at the log.

```bash
sudo journalctl -u k3s -n 50
```

**Step 2:** If it mentions `node-taint` or the config file, check `/etc/rancher/k3s/config.yaml` for typos, then restart:

```bash
sudo systemctl restart k3s
```
