# Prometheus Didn't Fix My Cluster. It Exposed a Design Problem.

After building out my Kubernetes homelab with Cilium, MetalLB, NFS-backed persistent storage and ArgoCD, I decided it was time to add monitoring.
Rather than deploying a full monitoring stack, I chose a more incremental approach. Grafana was deployed first using ArgoCD, followed by Prometheus as a separate application. My goal was to understand how the components worked together rather than immediately deploying a large bundled solution.
Prometheus deployed successfully and the web interface was accessible. One of the first queries I ran was:
```
up
```

This metric reports whether Prometheus can successfully scrape a target. A value of 1 indicates success, whilst 0 indicates the target is unreachable.

Almost immediately I noticed several scrape targets reporting:
```
up == 0
```

Looking at the target details revealed errors such as:
```
dial tcp 10.2.0.220:9963: connect: no route to host
```

My first thought was that Prometheus had been configured incorrectly. However, the error message suggested something different. Prometheus knew where the target was, but could not reach it.
Investigating the affected services revealed that the processes were running and listening correctly. The real issue was firewalld.
Earlier in the project I had already discovered and fixed several Kubernetes and Cilium networking issues by opening ports such as:

```
- 10250/tcp (Kubelet)
- 10256/tcp (Kube Proxy)
- 4240/tcp and udp (Cilium Health)
- 8472/udp (Cilium VXLAN)
```
These rules had originally been added directly to my Kubernetes prerequisites playbook. At the time this seemed reasonable, but Prometheus showed me the flaw in that approach.
The monitoring stack introduced additional requirements:

```
- 9100/tcp (Node Exporter)
- 9963/tcp (Cilium Operator metrics)
- 9964/tcp (Cilium Envoy metrics)
```

As new platform components were added, the firewall requirements continued to grow.
At that point I realised the firewall configuration had become its own concern and no longer belonged inside the cluster bootstrap process.
I refactored the playbook into two separate responsibilities:
```
k8s-prereqs.yml
```

Responsible for:

```
- Kubernetes packages
- Container runtime configuration
- Kernel modules
- Sysctl settings
```

firewall.yml

Responsible for:

```
- Kubernetes networking
- Cilium networking
- Monitoring ports
- Future platform services
```

Instead of defining every firewall rule as a separate task, I created a variable containing the required ports:

```
firewall_ports:
  - 6443/tcp
  - 10250/tcp
  - 10256/tcp
  - 4240/tcp
  - 4240/udp
  - 8472/udp
  - 9100/tcp
  - 9963/tcp
  - 9964/tcp
  - 30000-32767/tcp
  - 30000-32767/udp
```

The playbook then iterates through the list:
```
- name: Open required firewall ports
  ansible.posix.firewalld:
    port: "{{ item }}"
    permanent: true
    state: enabled
    immediate: true
  loop: "{{ firewall_ports }}"
```

This follows a principle I've found increasingly useful throughout the homelab:

Keep the logic stable and change the data.

The task never changes. The list of ports does.

After applying the updated firewall configuration, Prometheus immediately reported all targets as healthy and the Target Health page turned green across the cluster.

The biggest lesson from this exercise wasn't about Prometheus. It was about observability.

Monitoring didn't solve the problem. Monitoring revealed the problem.

Without Prometheus, I could have continued operating the cluster unaware that several metrics endpoints were unreachable. Within minutes of deployment, Prometheus highlighted configuration gaps that had gone unnoticed during the original build process.

It's another reminder that infrastructure doesn't stop once services are running. The real value comes from being able to observe, validate and continuously improve the platform after deployment.

