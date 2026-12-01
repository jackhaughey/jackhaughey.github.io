# Why I Ran kubectl patch svc grafana -n grafana -p '{"spec":{"type":"LoadBalancer"}}'


When I installed Grafana into my Kubernetes cluster, the service was initially created with a default service type, usually ClusterIP. That means Grafana was only reachable from inside the cluster.
To make Grafana accessible from my local network, I changed the service type to LoadBalancer using:

```

kubectl patch svc grafana \
  -n grafana \
  -p '{"spec":{"type":"LoadBalancer"}}'
```

## Breaking Down the Command

### kubectl

The Kubernetes command-line client.
Everything after this tells Kubernetes which object to modify and how to modify it.
patch
Instead of replacing the entire resource definition, a patch updates only the fields specified.
Think of it like editing a single line in a configuration file rather than rewriting the whole file.

### svc grafana
Targets the Kubernetes Service named grafana.
A Service provides stable network access to a set of Pods.
User → Service → Grafana Pod(s)

### -n grafana
Specifies the namespace.
Without this, Kubernetes looks in the default namespace and may not find the service.

### -p
Provides the patch data directly on the command line.
The patch is expressed as JSON:
```
{
  "spec": {
    "type": "LoadBalancer"
  }
}
```

Only this field is modified. Everything else in the Service remains unchanged.

## What Actually Changes?
Before:
```
spec:
  type: ClusterIP
```

After:
```
spec:
  type: LoadBalancer
```

This tells Kubernetes:
"Expose this service outside the cluster using the LoadBalancer mechanism."

## Why Would I Do This?

### ClusterIP (Default)
A ClusterIP service is only reachable from within Kubernetes.


Kubernetes Cluster
```
 ├─ Service (ClusterIP)
 └─ Grafana Pod
```

Useful for internal applications that should not be externally accessible.

### LoadBalancer
A LoadBalancer service asks Kubernetes to provide an external IP address.
```
Home Network/User
       │
       ▼
 External IP
       │
       ▼
 Service (LoadBalancer)
       │
       ▼
 Grafana Pod
```

Once assigned, Grafana can be reached from outside the cluster.


# Why Use patch Instead of Editing YAML?
It is quick and convenient for testing.
Instead of:

```
kubectl edit svc grafana -n grafana
```

or updating Git and waiting for Argo CD, I can make a small change immediately from the command line.
This is especially useful when troubleshooting networking.

##GitOps Considerations

In an Argo CD environment, this change is usually temporary.

If the Service definition in Git still says:
```
type: ClusterIP
```

then Argo CD will eventually detect drift:
```
Git:        ClusterIP
Cluster:    LoadBalancer
```

and report the application as OutOfSync.
The permanent fix is to update the manifest or Helm values in Git and allow Argo CD to reconcile the change.

