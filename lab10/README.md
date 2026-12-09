# RBAC in Kubernetes

Kubernetes is a container orchestration system for deploying and managing containerized applications at scale. Role-Based Access Control (RBAC) controls access to its resources based on user roles and permissions.

## 1. Kubernetes Architecture

Kubernetes has two parts: the **Control Plane** (Master Node), which maintains the cluster's desired state, and the **Compute Nodes** (Worker Nodes), which run the application workloads.

### 1.1 Control Plane components

| Component                | Role                           |
| ------------------------ | ------------------------------ |
| API Server               | Cluster entry point, REST API  |
| etcd                     | Key-value store for state      |
| Scheduler                | Assigns Pods to nodes          |
| Controller Manager       | Runs state control loops       |
| Cloud Controller Manager | Integrates with cloud provider |

### 1.2 Worker Node components

| Component         | Role                        |
| ----------------- | --------------------------- |
| Kubelet           | Keeps assigned Pods healthy |
| Container Runtime | Runs the containers         |
| kube-proxy        | Maintains network rules     |
| Pods              | Smallest deployable unit    |

### 1.3 Core Kubernetes objects

| Object          | Purpose                       |
| --------------- | ----------------------------- |
| Pod             | Abstraction over a container  |
| Service         | Static IP for Pods            |
| Ingress         | External application access   |
| ConfigMap       | External non-sensitive config |
| Secret          | Sensitive config data         |
| Volume          | Persistent Pod storage        |
| Virtual network | Node-to-node communication    |

## 2. RBAC Core Concepts

RBAC rules are built from three elements:

- **Subject:** entity performing an action (user, group, or service account).
- **Verb:** action performed, such as `get`, `create`, `delete`.
- **Resource:** object acted on, such as `pods`, `services`, `nodes`.

> Example: to let user `john` delete pods — `john` is the Subject, `delete` is the Verb, `pods` is the Resource.

### 2.1 RBAC objects

| Object             | Defines     | Scope            |
| ------------------ | ----------- | ---------------- |
| Role               | Permissions | Single namespace |
| ClusterRole        | Permissions | Cluster-wide     |
| RoleBinding        | Subjects    | Single namespace |
| ClusterRoleBinding | Subjects    | Cluster-wide     |

- **Roles, ClusterRoles:** define the _what_ (permissions granted).
- **Bindings:** define the _who_, linking subjects to those permissions.

### 2.2 Subject types

| Subject         | Description                |
| --------------- | -------------------------- |
| User            | Individual human account   |
| Group           | Collection of users        |
| Service Account | Identity for Pods and apps |

- **Wildcard access:** grants permissions to many users or groups at once.

### 2.3 API groups and resources

- **Core group:** fundamental resources `pods`, `services`, `namespaces`.
- **Other groups:** use-case resources, e.g. extensions with `deployments`, `replicasets`.

## 3. Implementing RBAC

RBAC objects are usually written in YAML and applied with `kubectl`. The general workflow:

1. Define **Roles** / **ClusterRoles** (the permissions).
2. Define **RoleBindings** / **ClusterRoleBindings** (the subjects granted those permissions).

This fine-tunes permissions so each subject can do only what it needs, and nothing more.

### 3.1 Create a Role

```bash
kubectl create role <role-name> --verb=<verb> --resource=<resource> \
  [--resource-name=<resource-name>] [--namespace=<namespace>]
```

| Option            | Meaning                     |
| ----------------- | --------------------------- |
| `<role-name>`     | Meaningful descriptive name |
| `--verb`          | Allowed actions             |
| `--resource`      | Target resource types       |
| `--resource-name` | Restrict to named resource  |
| `--namespace`     | Restrict to namespace       |

Example — read-only access to pods:

```bash
kubectl create role example-role --verb=get,list,watch --resource=pods
```

### 3.2 Create a RoleBinding

```bash
kubectl create rolebinding <binding-name> --role=<role> \
  [--user=<user>] [--group=<group>] [--serviceaccount=<service-account>] \
  [--namespace=<namespace>]
```

| Option             | Meaning                 |
| ------------------ | ----------------------- |
| `<binding-name>`   | Meaningful binding name |
| `--role`           | Existing role to bind   |
| `--user`           | Bind to a user          |
| `--group`          | Bind to a group         |
| `--serviceaccount` | Bind to service account |
| `--namespace`      | Restrict to namespace   |

Example — bind `example-role` to `test-user`:

```bash
kubectl create rolebinding example-binding --role=example-role --user=test-user
```

> ClusterRoles and ClusterRoleBindings use the same syntax with `kubectl create clusterrole` and `kubectl create clusterrolebinding`.

## 4. RBAC Usage Scenarios

| Scenario            | Purpose                         |
| ------------------- | ------------------------------- |
| Isolating teams     | Scope roles to namespaces       |
| Limiting access     | Protect sensitive resources     |
| Restricting ops     | Grant only required verbs       |
| Admin control       | Bind admin ClusterRole narrowly |
| Account permissions | Constrain service accounts      |
