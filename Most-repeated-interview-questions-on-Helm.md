# **Helm – Standard Repository Structure and Interview Questions**

## **1. Standard Helm chart structure**

When we create a Helm chart using `helm create my-app`, we get a structure similar to this:

```
my-app/
├── Chart.yaml
├── values.yaml
├── .helmignore
├── charts/
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── hpa.yaml
    ├── serviceaccount.yaml
    ├── _helpers.tpl
    ├── NOTES.txt
    └── tests/
        └── test-connection.yaml
```

### **Purpose of each file**

| File / Folder         | Purpose                                                           |
| --------------------- | ----------------------------------------------------------------- |
| `Chart.yaml`          | Chart metadata, name, version and dependencies                    |
| `values.yaml`         | Default configuration values                                      |
| `templates/`          | Kubernetes resource templates                                     |
| `deployment.yaml`     | Application deployment configuration                              |
| `service.yaml`        | Application service configuration                                 |
| `ingress.yaml`        | External application access                                       |
| `hpa.yaml`            | Automatic pod scaling                                             |
| `serviceaccount.yaml` | Service account configuration                                     |
| `_helpers.tpl`        | Reusable named templates, labels and naming logic                 |
| `charts/`             | Dependent Helm charts                                             |
| `.helmignore`         | Files excluded during packaging                                   |
| `NOTES.txt`           | Instructions displayed after installation                         |
| `tests/`              | Helm release test resources                                       |
| `Chart.lock`          | Locked dependency versions, generated when resolving dependencies |

## **2. Real-time production Helm Git repository structure**

A common enterprise repository structure for managing multiple environments:

```
helm-repository/
├── README.md
├── Jenkinsfile
├── charts/
│   └── my-app/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── .helmignore
│       └── templates/
│           ├── deployment.yaml
│           ├── service.yaml
│           ├── ingress.yaml
│           ├── configmap.yaml
│           ├── serviceaccount.yaml
│           ├── hpa.yaml
│           ├── pdb.yaml
│           ├── networkpolicy.yaml
│           └── _helpers.tpl
├── environments/
│   ├── dev/
│   │   └── values.yaml
│   ├── qa/
│   │   └── values.yaml
│   ├── staging/
│   │   └── values.yaml
│   └── prod/
│       └── values.yaml
└── argocd/
    ├── dev-application.yaml
    ├── qa-application.yaml
    └── prod-application.yaml
```

This is a recommended Git repository layout, not a mandatory Helm standard.

### **How deployment works**

We maintain a common Helm chart and separate values files for each environment. Jenkins validates the chart, and Argo CD synchronizes the application with Kubernetes.

# **Most repeated Helm interview questions and answers**

## **3. Helm fundamentals**

### **1. What is Helm?**

- Helm is a package manager for Kubernetes.
- It helps us deploy and manage Kubernetes applications.
- It combines multiple Kubernetes YAML files into a Helm chart.
- It supports installation, upgrades, versioning and rollback.

### **2. Why do we use Helm?**

- To avoid maintaining duplicate Kubernetes YAML files.
- To deploy applications across multiple environments.
- To manage application configurations centrally.
- To simplify deployment, upgrades and rollback.

### **3. What are the main components of Helm?**

| Component  | Description                               |
| ---------- | ----------------------------------------- |
| Chart      | Package containing Kubernetes templates   |
| Release    | Installed instance of a chart             |
| Repository | Location where packaged charts are stored |
| Values     | Configuration passed to templates         |
| Template   | Dynamic Kubernetes YAML file              |

### **4. What is the difference between Helm and Docker?**

| Docker                      | Helm                                       |
| --------------------------- | ------------------------------------------ |
| Builds and runs containers  | Manages Kubernetes application deployments |
| Uses Dockerfile             | Uses Helm charts                           |
| Produces container images   | Renders Kubernetes manifests               |
| Manages container packaging | Manages application releases               |

### **5. What is the difference between Helm and Kubernetes?**

- Kubernetes manages containerized applications.
- Helm simplifies application deployment on Kubernetes.
- Kubernetes accepts resource manifests.
- Helm dynamically generates those manifests using templates and values.

### **6. What is the difference between a Helm chart and a release?**

A chart is a reusable application package, whereas a release is an installed instance of that chart.

For example:

```
helm install app-dev ./my-app
helm install app-prod ./my-app
```

Here, we have one chart but two different releases.

### **7. What is the difference between Helm 2 and Helm 3?**

| Helm 2                       | Helm 3                                   |
| ---------------------------- | ---------------------------------------- |
| Uses Tiller                  | No Tiller                                |
| Client-server architecture   | Direct communication with Kubernetes API |
| Tiller manages releases      | Helm manages releases directly           |
| Additional security concerns | Uses Kubernetes RBAC permissions         |

## **4. Helm configuration and templates**

### **8. What is Chart.yaml?**

It contains metadata about the Helm chart, including chart name, version, application version and dependencies.

```
apiVersion: v2
name: my-app
description: Application Helm chart
type: application
version: 1.0.0
appVersion: "2.0.0"
```

### **9. What is the difference between version and appVersion?**

- `version` represents the Helm chart version.
- `appVersion` represents the application version.
- Both can be maintained independently.
- Changing `appVersion` alone does not automatically update the container image.

### **10. What is values.yaml?**

It contains default configuration values for the Helm chart.

```
replicaCount: 2

image:
  repository: nginx
  tag: "1.28"

service:
  type: ClusterIP
  port: 80
```

We can override these values based on the environment.

### **11. What is the templates folder?**

It contains Kubernetes YAML templates. Helm replaces dynamic variables with actual configuration values during rendering.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: my-app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

### **12. What is \_helpers.tpl?**

- It contains reusable named templates.
- We use it for common labels, names and annotations.
- It avoids repeating the same template logic.
- It is not rendered as a standalone Kubernetes resource.

Example:

```
{{- define "my-app.name" -}}
{{ .Chart.Name }}
{{- end }}
```

We can reuse it inside another template:

```
metadata:
  name: {{ include "my-app.name" . }}
```

### **13. What are built-in objects in Helm?**

| Object               | Purpose                     |
| -------------------- | --------------------------- |
| `.Values`            | Configuration values        |
| `.Release.Name`      | Release name                |
| `.Release.Namespace` | Release namespace           |
| `.Chart.Name`        | Chart name                  |
| `.Chart.Version`     | Chart version               |
| `.Capabilities`      | Kubernetes API capabilities |
| `.Files`             | Access chart files          |

### **14. How do you manage multiple environments using Helm?**

We maintain a common Helm chart and separate values files for development, QA and production.

**dev-values.yaml**

```
replicaCount: 1
resources:
  limits:
    cpu: 200m
    memory: 256Mi
```

**prod-values.yaml**

```
replicaCount: 5
resources:
  limits:
    cpu: 1000m
    memory: 1Gi
```

```
helm upgrade --install my-app ./my-app \
  -f prod-values.yaml -n production
```

### **15. What is the priority of Helm values?**

From highest to lowest priority:

1

\--set command-line values

2

Custom values file (-f)

3

Parent chart values for subcharts

4

Default chart values.yaml

When multiple values files are passed, the rightmost file takes priority for conflicting values.

### **16. What are if, range and with in Helm?**

| Function  | Purpose                       |
| --------- | ----------------------------- |
| `if`      | Conditional resource creation |
| `range`   | Iterate over a list or map    |
| `with`    | Change the template scope     |
| `include` | Reuse named templates         |
| `default` | Provide a fallback value      |
| `nindent` | Add newline and indentation   |

Example:

```
{{- if .Values.ingress.enabled }}
# Ingress configuration
{{- end }}
```

## **5. Helm deployment and lifecycle**

### **17. How do you install a Helm chart?**

```
helm install my-app ./my-app \
  -n development --create-namespace
```

### **18. How do you upgrade a Helm release?**

```
helm upgrade my-app ./my-app \
  -n development
```

In CI/CD, we commonly use:

```
helm upgrade --install my-app ./my-app \
  -n development --create-namespace
```

It installs the release if it does not exist, otherwise it upgrades it.

### **19. How do you roll back a Helm release?**

First, I check the release history and identify the previous stable revision.

```
helm history my-app -n production

helm rollback my-app 2 -n production

helm status my-app -n production
```

After rollback, I verify pod status and application health.

### **20. What is a Helm revision?**

A revision represents a particular version of an installed Helm release. Whenever we perform an upgrade or rollback, Helm creates a new revision.

**Rev 1**

Install

**Rev 2**

Upgrade

**Rev 3**

Failed

**Rev 4**

Rollback to 2

### **21. What is helm lint?**

It checks the Helm chart for common structural, template and configuration issues.

```
helm lint ./my-app
```

### **22. What is helm template?**

It generates Kubernetes manifests from the Helm chart without deploying resources.

```
helm template my-app ./my-app
```

We use it to verify the generated YAML before deployment.

### **23. What is dry-run in Helm?**

It simulates an installation or upgrade without persisting application resources.

```
helm install my-app ./my-app --dry-run --debug
```

### **24. What is the difference between lint, template and dry-run?**

| Command         | Purpose                                |
| --------------- | -------------------------------------- |
| `helm lint`     | Checks chart quality and common errors |
| `helm template` | Renders Kubernetes manifests           |
| `--dry-run`     | Simulates installation or upgrade      |

### **25. What is --atomic in Helm?**

In Helm 3, the `--atomic` flag automatically rolls back an upgrade if it fails. For a failed installation, it removes the failed installation.

```
helm upgrade --install my-app ./my-app \
  --atomic --timeout 5m
```

It also enables waiting for resources to become ready.

### **26. What are Helm hooks?**

Helm hooks allow us to perform additional activities during the release lifecycle.

Common hooks include:

- `pre-install`
- `post-install`
- `pre-upgrade`
- `post-upgrade`
- `pre-delete`
- `post-rollback`

For example, we can run a database migration Job before an application upgrade.

### **27. What are Helm dependencies?**

Dependencies allow us to include other Helm charts inside a parent chart.

```
dependencies:
  - name: redis
    version: "20.6.3"
    repository: https://charts.bitnami.com/bitnami
```

```
helm dependency update ./my-app
helm dependency build ./my-app
```

### **28. Where does Helm store release information?**

By default, Helm 3 stores release information in Kubernetes Secrets in the release namespace.

```
kubectl get secrets -n production \
  -l owner=helm
```

## **6. Real-time scenario-based interview questions**

### **29. Helm upgrade failed in production. How will you troubleshoot?**

- First, I check the Helm release status and history.
- Next, I check pod status, events and application logs.
- I verify image tags, resource limits and configuration changes.
- If required, I roll back to the previous stable revision.
- Finally, I verify application availability.

```
helm status my-app -n prod
helm history my-app -n prod
kubectl get pods -n prod
kubectl get events -n prod
helm rollback my-app 2 -n prod
```

### **30. How do you troubleshoot a Helm release stuck in pending-upgrade?**

- Check whether another deployment is running.
- Check release history and Kubernetes events.
- Check Helm hook Jobs and resource readiness.
- If no deployment is active, recover using an appropriate rollback.
- Verify release status before triggering another deployment.

```
helm history my-app -n prod
helm status my-app -n prod
kubectl get jobs -n prod
kubectl get events -n prod
```

### **31. How do you update only the image tag using Helm?**

```
helm upgrade my-app ./my-app \
  --reuse-values \
  --set image.tag=2.0.0 \
  -n production
```

In GitOps, I update the image tag in the Git values file and allow Argo CD to synchronize the change.

### **32. How do you manage secrets in Helm?**

- I avoid storing passwords directly in `values.yaml`.
- We can use AWS Secrets Manager or HashiCorp Vault.
- External Secrets Operator can synchronize secrets into Kubernetes.
- Helm templates reference the existing Kubernetes Secrets.

### **33. How do you integrate Helm with Jenkins?**

- Jenkins checks out the application code.
- It builds the Docker image and pushes it to ECR.
- It validates the Helm chart using lint and template commands.
- It updates the image tag in the deployment configuration.
- Jenkins deploys using Helm, or Argo CD handles deployment through GitOps.

### **34. How does Argo CD work with Helm?**

- We maintain Helm charts and values files in Git.
- Argo CD monitors the Git repository.
- It uses Helm to render Kubernetes manifests.
- It compares the desired state with the actual cluster state.
- It synchronizes changes based on the configured sync policy.

**Important:** Argo CD uses Helm for template rendering. Argo CD manages the application lifecycle rather than creating a traditional Helm release.

### **35. Helm deployment is successful, but the application is not working. What will you check?**

- Check pod status and application logs.
- Verify readiness and liveness probes.
- Check Service selectors, endpoints and target ports.
- Verify Ingress, DNS and load balancer configuration.
- Check ConfigMaps, Secrets and application dependencies.

```
kubectl get pods,svc,ingress -n prod
kubectl get endpoints -n prod
kubectl describe pod my-pod -n prod
kubectl logs my-pod -n prod
```

### **36. What is the difference between a Helm repository and a Git repository?**

- A Git repository stores chart source code and configuration files.
- A traditional Helm repository stores packaged `.tgz` charts and an `index.yaml` file.
- OCI registries such as AWS ECR can also store packaged Helm charts.
- Git is mainly used for version control, while chart repositories and OCI registries are used for chart distribution.

## **7. Most important Helm commands**

| Command                     | Purpose                         |
| --------------------------- | ------------------------------- |
| `helm version`              | Check Helm version              |
| `helm create my-app`        | Create chart structure          |
| `helm list -A`              | List releases across namespaces |
| `helm repo list`            | List chart repositories         |
| `helm repo add`             | Add chart repository            |
| `helm repo update`          | Update repository index         |
| `helm search repo nginx`    | Search charts                   |
| `helm install`              | Install release                 |
| `helm upgrade`              | Upgrade release                 |
| `helm rollback`             | Roll back release               |
| `helm uninstall`            | Remove release                  |
| `helm history my-app`       | Check release history           |
| `helm status my-app`        | Check release status            |
| `helm lint ./my-app`        | Validate chart                  |
| `helm template ./my-app`    | Generate manifests              |
| `helm package ./my-app`     | Package chart                   |
| `helm get values my-app -a` | Check computed release values   |
| `helm get manifest my-app`  | Check deployed manifests        |
| `helm dependency update`    | Resolve chart dependencies      |
| `helm test my-app`          | Execute release tests           |
| `helm show values`          | Display chart default values    |

## **8. Top 15 topics to prepare before an interview**

### **Helm interview preparation**

0/15

Helm chart folder structure

Chart.yaml vs values.yaml

Chart vs Release

Helm vs Kubernetes

\_helpers.tpl file

Helm template variables

Environment-specific values files

Values precedence

Install and upgrade

Rollback and revision history

Lint vs template vs dry-run

Atomic flag

Helm upgrade troubleshooting

Helm with Jenkins

Helm with Argo CD

0% completed

For your DevOps experience level, focus more on **Helm repository structure, multiple environment configurations, Jenkins integration, Argo CD integration, failed upgrades and rollback scenarios.** These are particularly important for practical DevOps interviews.