# Part 01: What problem does Kubernetes actually solve?
https://youtu.be/kThvNltQwAw
*Notes v1.0.0 · Checked against the Kubernetes v1.38 docs on 27 December 2026 · [All parts](../README.md)*

**Short answer:** once an application runs as many copies on many machines, someone has to keep all of them healthy, reachable and up to date. Kubernetes turns that work into software. You declare the state you want, and controllers keep working to make it real.

Most introductions start with Pods. This one starts with the infrastructure problem, because Pods make little sense until you know what they are for.

## Contents

1. [It starts simple](#1-it-starts-simple)
2. [Then one server is not enough](#2-then-one-server-is-not-enough)
3. [How this was managed before Kubernetes](#3-how-this-was-managed-before-kubernetes)
4. [What containers solved, and what they left open](#4-what-containers-solved-and-what-they-left-open)
5. [What Kubernetes is](#5-what-kubernetes-is)
6. [The core idea: desired state and reconciliation](#6-the-core-idea-desired-state-and-reconciliation)
7. [How Kubernetes answers each problem](#7-how-kubernetes-answers-each-problem)
8. [A small example](#8-a-small-example)
9. [What Kubernetes does not do](#9-what-kubernetes-does-not-do)
10. [When you may not need it](#10-when-you-may-not-need-it)
11. [Official references](#11-official-references)

## 1. It starts simple

Take an ASP.NET Core API with a database, a cache and a few external dependencies:

```mermaid
flowchart TD
    C[Client] --> A[ASP.NET Core API]
    A --> P[(PostgreSQL)]
    A --> R[(Redis)]
    A --> E[External APIs]
```

At first, the API runs on one physical or virtual server. Deploying means copying files and restarting a service. If something breaks, there is one place to look.

This setup is fine for many applications. It has two limits: the server is a single point of failure, and it can only handle so much traffic.

## 2. Then one server is not enough

Traffic grows, so you run the same API on three servers:

```mermaid
flowchart TD
    C[Clients] --> LB[Load balancer]
    LB --> S1[Server 1: API]
    LB --> S2[Server 2: API]
    LB --> S3[Server 3: API]
```

The application code has barely changed, but the work around it has multiplied:

| Concern | The question you now have to answer |
| --- | --- |
| Load balancing | Which copy should receive this request? |
| Service discovery | How do other services find the copies when addresses change? |
| Health checking | Is this copy working, or is it only running? |
| Instance replacement | Who starts a new copy when one dies? |
| Scaling | Who adds copies at peak, and removes them later? |
| Rolling deployment | How do we ship version 2 without downtime? |
| Configuration | How does each copy get the right settings? |
| Secrets | Where do passwords and keys live? |
| Networking | Who can talk to whom? |
| Resource isolation | What stops one app from starving another? |
| Monitoring | How do we know something is wrong? |
| Failure recovery | What happens at 3 AM when a server dies? |

All of these come down to one question:

> Who manages all these application instances, and keeps them in the state we want?

## 3. How this was managed before Kubernetes

These problems are older than Kubernetes, and teams did solve them. The solutions were usually separate tools and scripts that each team had to connect and maintain.

| Concern | Common approach |
| --- | --- |
| Load balancing | NGINX, HAProxy or a hardware or cloud load balancer, with a list of servers |
| Restarting a crashed process | systemd, Windows Services or IIS, on that one machine |
| Deployment | A runbook, shell scripts or a CI job that connects to each server |
| Server configuration | Tools such as Ansible, Chef or Puppet |
| Scaling | Add a VM by hand, or use a cloud auto-scaling group |
| Dead server | An alert, and a person on call |

A manual rolling deployment looked something like this:

```text
for each server:
    take it out of the load balancer
    stop version 1
    copy version 2 and start it
    check that it is healthy
    put it back in the load balancer
if anything fails:
    work out which servers have which version, and undo it
```

This is mostly **imperative**: you list the steps, in order. It works, but it has weak points:

- A script describes the steps. It does not keep watching the result after it finishes.
- If it stops halfway, servers can end up on different versions.
- Small manual fixes build up until no two servers are quite the same. This is called configuration drift.
- Recovery often depends on a person noticing.

To be fair to the older tools, "before" was not all manual. Configuration management tools like Puppet already used a declarative model, and cloud auto-scaling groups could replace failed VMs. What Kubernetes offers is one consistent model and one API for all of this at the level of the application.

## 4. What containers solved, and what they left open

The official Kubernetes overview describes three eras of deployment ([source][overview]):

| Era | How apps ran | What was still hard |
| --- | --- | --- |
| Traditional | Directly on physical servers | No resource boundaries, so one app could starve the others |
| Virtualized | In VMs, several per physical server | Better isolation, but each VM carries a full operating system |
| Container | In containers that share the host's operating system | Lighter and portable, but there are now many more things to manage |

Containers answer the question "how do I package and run my app the same way everywhere?" They don't answer "how do I run 50 of them on 10 machines, and what happens when one of those machines fails?"

That second question is called **container orchestration**, and it is where Kubernetes fits.

## 5. What Kubernetes is

Kubernetes is an open source platform for managing containerized workloads and services, built around declarative configuration and automation ([source][overview]). Google open sourced it in 2014, drawing on about 15 years of running production workloads at scale. Google's earlier internal system, Borg, is described in a [public research paper][borg].

## 6. The core idea: desired state and reconciliation

If you take one thing from this page, take this section.

### From steps to outcomes

| Imperative thinking | Declarative thinking |
| --- | --- |
| Start three instances | Three instances should exist |
| If one crashes, start another | Three instances should exist |
| Stop v1, then start v2 | The version should be v2 |

With Kubernetes you mainly write the right-hand column:

```yaml
replicas: 3
image: my-api:v2
```

In plain words: "I want three copies of this application running, on this version."

`kubectl` also has imperative commands, which are handy for learning and quick tests. The docs describe the trade-offs between the [different approaches][object-management].

### Spec and status

Most Kubernetes objects that represent something running have two parts ([source][objects]):

- **`spec`** is the desired state. You write it.
- **`status`** is the current state. The system reports it.

### The control loop

A **controller** is a loop that never ends. It watches part of the cluster and acts to move the current state closer to the desired state ([source][controller]).

```mermaid
flowchart LR
    O[Observe current state] --> C{Matches desired state?}
    C -- Yes --> O
    C -- No --> A[Act to close the gap]
    A --> O
```

The official docs compare it to a thermostat. You set a temperature, and the thermostat turns the heating on or off to reach it. You never tell it how long to run.

This process is called **reconciliation**:

| Desired | Actual | What happens |
| --- | --- | --- |
| 3 Pods | 3 Pods | Nothing. The controller keeps watching. |
| 3 Pods | 2 Pods | A replacement Pod is created. |
| 3 Pods | 4 Pods | The extra Pod is removed. |

A **Pod** is the smallest unit you deploy in Kubernetes: one or more containers that run together.

### Who does what

It is easy to say "Kubernetes restarts it", but different parts do different jobs:

- **You** create a Deployment.
- The **Deployment controller** creates a ReplicaSet for that version of the app.
- The **ReplicaSet controller** keeps the number of Pods right ([source][replicaset]).
- The **scheduler** picks a node (a machine in the cluster) for each new Pod.
- The **kubelet** on that node makes sure the containers run.

Controllers mostly don't run containers themselves. They ask the API server for changes, and other components carry them out.

### A crashed container and a lost node are different

- **A container crashes:** by default, the kubelet restarts it inside the same Pod, on the same node. Repeated crashes wait longer between restarts, up to five minutes.
- **A node dies:** its Pods do not move. After a timeout they are marked for deletion, and the controller creates new Pods, which can be placed on healthy nodes.

So recovery from a lost node is automatic, but not instant ([source][pod-lifecycle]).

## 7. How Kubernetes answers each problem

These are the same twelve concerns from section 2:

| Concern | Kubernetes building block | Good to know |
| --- | --- | --- |
| Load balancing | [Service][service] | For HTTP traffic from outside, look at [Gateway API][gateway]. The project recommends it over [Ingress][ingress], whose API is frozen but still supported. |
| Service discovery | [Service][service] and [cluster DNS][dns] | Pods come and go, and the Service gives them one stable name and address. |
| Health checking | [Liveness, readiness and startup probes][probes] | A failed liveness probe restarts the container. A failed readiness probe only stops traffic to that Pod. |
| Instance replacement | [ReplicaSet][replicaset], through a Deployment | Use a Deployment instead of managing ReplicaSets yourself. |
| Scaling | [HorizontalPodAutoscaler][hpa] | You set it up. CPU and memory scaling need a metrics source, usually the Metrics Server add-on. |
| Rolling deployment | [Deployment][deployment] | By default, at most 25% of Pods are unavailable and at most 25% extra are created during an update. |
| Configuration | [ConfigMap][configmap] | Environment variables from a ConfigMap don't update in a running Pod. It has to be restarted. |
| Secret management | [Secret][secret] | Not encrypted in etcd by default. See section 9. |
| Networking | Pod network and [NetworkPolicy][network-policy] | By default all Pods can talk to each other. Policies need a network plugin that enforces them. |
| Resource isolation | [Requests and limits][resources] | Over the CPU limit, a container is slowed down. Over the memory limit, it can be killed. |
| Monitoring | [Metrics endpoints][metrics] only | You choose and run the monitoring tools. |
| Failure recovery | Controllers and the kubelet | See section 6. |

## 8. A small example

The [`manifests`](manifests) folder describes a sample ASP.NET Core app using Microsoft's public sample image:

- [`deployment.yaml`](manifests/deployment.yaml): three copies, with health probes and resource limits
- [`service.yaml`](manifests/service.yaml): one stable address for those copies

To try it, you need a cluster (a local one such as [kind](https://kind.sigs.k8s.io/) or [minikube](https://minikube.sigs.k8s.io/) is enough) and `kubectl`:

```bash
kubectl apply -f manifests/
kubectl get pods -l app=my-api
```

To watch reconciliation happen, run this in one terminal:

```bash
kubectl get pods -l app=my-api --watch
```

Then delete one Pod from another terminal, using a name from the list:

```bash
kubectl delete pod <pod-name>
```

A new Pod with a different name should appear. You asked for three, so the controller works to get back to three.

Clean up:

```bash
kubectl delete -f manifests/
```

## 9. What Kubernetes does not do

The [official overview][overview] has a section on what Kubernetes is not. The points that matter most to a developer:

- **It does not build your code or deploy your source.** You still need a CI/CD pipeline and a container image.
- **It does not include databases, caches or middleware as built-in services.** They can run on Kubernetes, but you operate them.
- **It does not choose your logging, monitoring or alerting.** You add those.
- **It does not encrypt Secrets by default.** They are stored unencrypted in etcd, the cluster's data store, until you [enable encryption at rest][encrypt]. Restrict who can read them as well.
- **It does not fix the application.** If the API has a bug, Kubernetes will run three copies of that bug.

## 10. When you may not need it

This section is my own view, not the official docs.

Kubernetes removes some work and adds some: a cluster to upgrade, networking to understand and YAML to maintain. A simpler option may be better when:

- one small application runs comfortably on one server
- short downtime during a deployment is acceptable
- nobody on the team has time to run a cluster
- a managed app platform already covers what you need

It starts to pay off when you have several services, frequent releases, uneven traffic, or a real cost when a server fails.

## Summary

1. Running one copy of an app is easy. Running many copies reliably is the hard part.
2. Traditionally, people and scripts carried out the steps, and people watched the result.
3. Containers standardised packaging. They did not manage a fleet of machines.
4. In Kubernetes you declare the desired state, and controllers keep reconciling the actual state with it.
5. It is not a complete platform. Builds, monitoring and Secret encryption are still your job.

**Next, Part 02:** what is inside a cluster: the API server, etcd, the scheduler, controllers and the kubelet.

## 11. Official references

All links were checked on 27 December 2026.

| Topic | Link |
| --- | --- |
| Overview, history, and what Kubernetes is not | [kubernetes.io/docs/concepts/overview][overview] |
| Cluster architecture | [kubernetes.io/docs/concepts/architecture][architecture] |
| Controllers | [kubernetes.io/docs/concepts/architecture/controller][controller] |
| Objects, spec and status | [kubernetes.io/docs/concepts/overview/working-with-objects][objects] |
| Imperative and declarative management | [Object management][object-management] |
| Pod lifecycle | [Pod lifecycle][pod-lifecycle] |
| Deployment | [Deployment][deployment] |
| ReplicaSet | [ReplicaSet][replicaset] |
| Service | [Service][service] |
| DNS for Services and Pods | [DNS][dns] |
| Gateway API | [Gateway API][gateway] |
| Ingress | [Ingress][ingress] |
| Probes | [Probes][probes] |
| Horizontal Pod autoscaling | [HPA][hpa] |
| ConfigMap | [ConfigMap][configmap] |
| Secret | [Secret][secret] |
| Encrypting Secrets at rest | [Encrypt data][encrypt] |
| Requests and limits | [Resource management][resources] |
| Network policies | [Network policies][network-policy] |
| System metrics | [System metrics][metrics] |
| Supported versions | [kubernetes.io/releases](https://kubernetes.io/releases/) |
| Google's Borg paper | [research.google][borg] |

---

Written by **Piyush** · [LinkedIn](https://www.linkedin.com/in/piyushsingh02) · [GitHub](https://github.com/piyushsingh022002) · [Portfolio](portfoliopiyushsingh.vercel.app)

[overview]: https://kubernetes.io/docs/concepts/overview/
[architecture]: https://kubernetes.io/docs/concepts/architecture/
[controller]: https://kubernetes.io/docs/concepts/architecture/controller/
[objects]: https://kubernetes.io/docs/concepts/overview/working-with-objects/
[object-management]: https://kubernetes.io/docs/concepts/overview/working-with-objects/object-management/
[pod-lifecycle]: https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
[deployment]: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
[replicaset]: https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/
[service]: https://kubernetes.io/docs/concepts/services-networking/service/
[dns]: https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/
[gateway]: https://kubernetes.io/docs/concepts/services-networking/gateway/
[ingress]: https://kubernetes.io/docs/concepts/services-networking/ingress/
[probes]: https://kubernetes.io/docs/concepts/workloads/pods/probes/
[hpa]: https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/
[configmap]: https://kubernetes.io/docs/concepts/configuration/configmap/
[secret]: https://kubernetes.io/docs/concepts/configuration/secret/
[encrypt]: https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/
[resources]: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
[network-policy]: https://kubernetes.io/docs/concepts/services-networking/network-policies/
[metrics]: https://kubernetes.io/docs/concepts/cluster-administration/system-metrics/
[borg]: https://research.google/pubs/large-scale-cluster-management-at-google-with-borg/
