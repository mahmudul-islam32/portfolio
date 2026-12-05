---
title: "Kubernetes NetworkPolicies: start with default deny, then allow what you need"
description: "By default every pod can reach every other pod. How to add a default-deny NetworkPolicy, allow DNS and app traffic explicitly, and test that the rules really apply."
date: 2026-12-05
tags: [kubernetes, firewalls, security, networking]
lang: en
---

## Every pod can talk to every pod

A fresh Kubernetes namespace behaves like a flat network. Any pod can open a connection to any other pod in the cluster, in any namespace, on any port. That is convenient while you are building, but it means a compromised frontend container can reach your database, your internal admin API, and whatever else happens to run in the cluster.

NetworkPolicies are the built-in way to put a firewall between pods. They are namespaced objects that select pods by label and describe which ingress and egress traffic is allowed. This post walks through the pattern I use: deny everything first, then open exactly the paths the application needs.

## Check that your cluster enforces them

A NetworkPolicy is only a request. The CNI plugin is what actually enforces it. Calico, Cilium, and Antrea enforce policies; some simple setups (for example plain Flannel) accept the objects and silently ignore them. Before relying on policies, find out which CNI you run:

```bash
kubectl get pods -n kube-system -o wide | grep -Ei 'calico|cilium|antrea|flannel|weave'
```

Managed clusters often need policy enforcement switched on explicitly, so check your provider's documentation. The test at the end of this post will also tell you whether enforcement works.

## How selection works

Two rules explain almost every surprise:

1. A pod that is not selected by any policy is wide open.
2. Once a pod is selected by at least one policy for a direction (ingress or egress), only traffic that some policy allows in that direction gets through. Policies are additive; there are no "deny" rules, only allow lists.

That is why the first policy in a namespace should select every pod and allow nothing.

## Step 1: default deny

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: shop
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

The empty `podSelector` matches all pods in the `shop` namespace. Listing both policy types with no rules blocks all incoming and outgoing traffic. Apply it in a staging namespace first, because it will break things immediately, which is the point.

## Step 2: allow DNS

The first thing that breaks is name resolution. Pods resolve service names through CoreDNS in `kube-system`, so egress to it has to be allowed:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: shop
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

The `kubernetes.io/metadata.name` label is set automatically on every namespace in current Kubernetes versions, so you don't have to label namespaces yourself. Check the CoreDNS pod labels with `kubectl get pods -n kube-system --show-labels`; `k8s-app: kube-dns` is the common default.

Note the indentation: `namespaceSelector` and `podSelector` are in the same list item, which means "pods with this label **in** this namespace". If you put a dash in front of `podSelector`, they become two separate items combined with OR, which is a much wider rule. This is the most common NetworkPolicy mistake.

## Step 3: allow the application paths

Say the namespace has three tiers labelled `app: web`, `app: api`, and `app: postgres`. The web pods receive traffic from the ingress controller, the API accepts traffic only from web, and Postgres accepts traffic only from the API.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-from-web
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: web
      ports:
        - protocol: TCP
          port: 8000
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-egress-to-api
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - protocol: TCP
          port: 8000
```

Because the default policy denies both directions, every connection needs two permissions: egress on the client side and ingress on the server side. Write the matching pair for API to Postgres on port 5432, and an ingress rule for the web pods that selects the namespace of your ingress controller (for example `kubernetes.io/metadata.name: ingress-nginx`).

The `port` is the container port the pod listens on, not the Service port. If your Service maps 80 to 8000, the policy must say 8000.

## Step 4: test it

Don't trust YAML you haven't tested. Start a throwaway pod with the label you want to impersonate and try to connect:

```bash
# Should succeed: pretend to be the web tier
kubectl run t1 -n shop --rm -it --image=busybox:1.36 \
  --labels=app=web --restart=Never -- wget -qO- -T 3 http://api:8000/health

# Should time out: an unlabelled pod reaching Postgres
kubectl run t2 -n shop --rm -it --image=busybox:1.36 \
  --restart=Never -- nc -zv -w 3 postgres 5432
```

If the second command connects, either a policy is too broad or your CNI is not enforcing policies at all. `kubectl describe networkpolicy -n shop` prints each policy in a readable form, which helps spot the OR-versus-AND indentation mistake.

## Practical tips

- Keep the policies in the same repository and Helm chart or Kustomize overlay as the application, so a new service and its allow rules ship together.
- Label pods by role (`app`, `tier`) consistently; policies are only as precise as your labels.
- External egress (to a payment API, to S3) can be allowed with `ipBlock`, but cloud IP ranges change. Many teams route outbound traffic through an egress proxy or use CNI-specific policies that match DNS names instead.
- Roll out namespace by namespace, starting with default deny in staging, and watch application logs for connection timeouts.

## Summary

NetworkPolicies turn a flat cluster network into explicit, reviewable paths. Start with a namespace-wide default deny, allow DNS, add an ingress and egress pair for each real connection, and prove it with a test pod. It takes an afternoon per namespace and removes a whole class of lateral movement if one container is ever compromised.
