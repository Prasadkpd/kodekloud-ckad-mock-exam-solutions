# KodeKloud CKAD Mock Exam 01 — Questions & Solutions


<details>
<summary><strong>Question 01 — Weight: 8/100</strong></summary>

## Question 01


**Weight: 8/100**

### Task

**SECTION: APPLICATION DESIGN AND BUILD**


For this question, please set the context to cluster1 by running:


```bash
kubectl config use-context cluster1
```


Create a pod named `tres-containers-pod` in the `ckad-multi-containers` namespace with three containers:

- **First container — `primero`:** Use the `busybox:1.28` image and set the `ORDER=FIRST` environment variable.
- **Second container — `segundo`:** Use the `nginx:1.17` image and expose port `8080`.
- **Third container — `tercero`:** Use the `busybox:1.31.1` image and set the `ORDER=THIRD` environment variable.


**NOTE:** All pod containers should be in the running state. The busybox containers exit at once without a command, so give them one that keeps them running (for example sleep 3600).


### Solution

Use below YAML to create desired pod:


```yaml
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: primero
  name: tres-containers-pod
  namespace: ckad-multi-containers
spec:
  containers:
  - env:
    - name: ORDER
      value: FIRST
    image: busybox:1.28
    name: primero
    command:
    - /bin/sh
    - -c
    - sleep 3600;
    resources: {}
  - image: nginx:1.17
    name: segundo
    ports:
    - containerPort: 8080
    resources: {}
  - env:
    - name: ORDER
      value: THIRD
    image: busybox:1.31.1
    name: tercero
    command:
    - /bin/sh
    - -c
    - sleep 3600;
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
```


### Evaluation details

- Is the primero container running?

- Is the primero container use busybox:1.28 image?

- Is the primero container environment variable well configured?

- Does the segundo container running?

- Does the segundo container use nginx:1.17 image?

- Is the segundo container expose at port 8080?

- Is the tercero container running?

- Is the tercero container use busybox:1.31.1 image?

- Is the tercero container environment variable well configured?

</details>



<details>
<summary><strong>Question 02 — Weight: 2/100</strong></summary>

## Question 02


**Weight: 2/100**

### Task

**SECTION: APPLICATION DESIGN AND BUILD**


For this question, please set the context to cluster1 by running:


```bash
kubectl config use-context cluster1
```


Create a StorageClass named `banana-sc-ckad08-str` with the following properties:

- **Provisioner:** `kubernetes.io/no-provisioner`
- **Volume binding mode:** `WaitForFirstConsumer`
- **Volume expansion:** Enabled (`allowVolumeExpansion: true`)


### Solution

Use below YAML to create desired storage-class:


```yaml
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: banana-sc-ckad08-str
provisioner: kubernetes.io/no-provisioner
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```


### Evaluation details

- Is banana-sc-ckad08-str storage class created?

</details>



<details>
<summary><strong>Question 03 — Weight: 8/100</strong></summary>

## Question 03


**Weight: 8/100**

### Task

**SECTION: APPLICATION DESIGN AND BUILD**


For this question, please set the context to cluster2 by running:


```bash
kubectl config use-context cluster2
```


Create a CronJob named `simple-node-job` in the `ckad-job` namespace with these requirements:

- Run every **30 minutes**.
- Use the `node` image.
- Run the command in a shell.
- List all running processes using `ps -eaf`.


### Solution

Create a YAML file with the content as below:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: simple-node-job
  namespace: ckad-job
spec:
  schedule: "*/30 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: simple-node-job
            image: node
            imagePullPolicy: IfNotPresent
            command:
            - /bin/sh
            - -c
            - ps -eaf
          restartPolicy: OnFailure
```


Then use kubectl apply -f file_name.yaml to create the required object.


### Evaluation details

- Is cronjob simple-node-job created?

- Does the cronjob use the node image?

- Does the cronjob run ps -eaf in a shell?

- Does the cronjob run every 30 minutes?

</details>



<details>
<summary><strong>Question 04 — Weight: 1/100</strong></summary>

## Question 04


**Weight: 1/100**

### Task

**SECTION: APPLICATION DESIGN AND BUILD**


For this question, please set the context to cluster3 by running:


```bash
kubectl config use-context cluster3
```


Create a Pod with the following requirements:

- **Namespace:** `ckad-pod-design`
- **Pod name:** `ckad-ubuntu-qwfefefwe`
- **Image:** `ubuntu`
- **Container name:** `ubuntu-server`
- **Command:** Sleep for `3600` seconds.


### Solution

Create a YAML file with the content as below:

```yaml
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: ckad-ubuntu-qwfefefwe
  name: ckad-ubuntu-qwfefefwe
  namespace: ckad-pod-design
spec:
  containers:
  - command:
    - sleep
    - "3600"
    image: ubuntu
    name: ubuntu-server
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
```


Then use kubectl apply -f file_name.yaml to create the required object.

Alternatively, you can use this command for similar outcome:

```bash
kubectl run ckad-ubuntu-qwfefefwe \
  --image=ubuntu \
  --restart=Always \
  --namespace=ckad-pod-design \
  --overrides='
{
  "apiVersion": "v1",
  "kind": "Pod",
  "metadata": {
    "name": "ckad-ubuntu-qwfefefwe"
  },
  "spec": {
    "restartPolicy": "Always",
    "containers": [
      {
        "name": "ubuntu-server",
        "image": "ubuntu",
        "command": ["sleep", "3600"]
      }
    ]
  }
}'
```


### Evaluation details

- Is the pod ckad-ubuntu-qwfefefwe running?

- Is the container image ubuntu?

- Is the required command available?

</details>



<details>
<summary><strong>Question 05 — Weight: 8/100</strong></summary>

## Question 05


**Weight: 8/100**

### Task

**SECTION: APPLICATION DEPLOYMENT**


For this question, please set the context to cluster3 by running:


```bash
kubectl config use-context cluster3
```


Create two identical environments running different application versions using the **blue/green deployment** method. Deploy a total of **10 application Pods** to help mitigate risks such as downtime and to support rollback capability.

Route traffic as follows:

- **70%** to `blue-apd`.
- **30%** to `green-apd`.
- Perform the development work on `cluster3`, which has sufficient resources for scalability and utility consumption.

**Blue deployment — `blue-apd`**

- Deployment name: `blue-apd`
- Deployment label: `type-one: blue`
- Image: `kodekloud/webapp-color:v1`
- Pod labels: `type-one: blue` and `version: v1`

**Green deployment — `green-apd`**

- Deployment name: `green-apd`
- Deployment label: `type-two: green`
- Image: `kodekloud/webapp-color:v2`
- Pod labels: `type-two: green` and `version: v1`

**Service — `route-apd-svc`**

- Service name: `route-apd-svc`
- Use a service type that allows access to the application from outside the cluster.
- Application port: `8080`
- Selector: `version: v1`

**NOTE:** Both deployments use the Pod label `version: v1`, so the Service selects Pods from both deployments. Set the replica counts so that the 10 Pods split traffic 70% / 30%. Create all resources in the `default` namespace.


You can check the status of the application from the terminal by running the curl command with the following syntax:

```bash
curl http://cluster3-controlplane:NODE-PORT
```


You can SSH into the cluster3 using ssh cluster3-controlplane command.


### Solution

Run the following command to change the context: -

```bash
kubectl config use-context cluster3
```


In this task, we will use the kubectl command. Here are the steps: -


Use the kubectl create command to create a deployment manifest file as follows: -

```bash
kubectl create deployment blue-apd --image=kodekloud/webapp-color:v1 --dry-run=client -o yaml > <FILE-NAME-1>.yaml
```


Do the same for the other deployment and service.


```bash
kubectl create deployment green-apd --image=kodekloud/webapp-color:v2 --dry-run=client -o yaml > <FILE-NAME-2>.yaml
```


```bash
kubectl create service nodeport route-apd-svc --tcp=8080:8080 --dry-run=client -oyaml > <FILE-NAME-3>.yaml
```


Open the file with any text editor such as vi or nano and make the changes as per given in the specifications. It should look like this: -

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    type-one: blue
  name: blue-apd
spec:
  replicas: 7
  selector:
    matchLabels:
      type-one: blue
      version: v1
  template:
    metadata:
      labels:
        version: v1
        type-one: blue
    spec:
      containers:
        - image: kodekloud/webapp-color:v1
          name: blue-apd
```


We will deploy a total of 10 application pods. Also, we have to route 70% traffic to blue-apd and 30% traffic to the green-apd deployment according to the task description.

Since the service distributes traffic to all pods equally, we have to set the replica count 7 to the blue-apd deployment so that the given service will send ~70% traffic to the deployment pods.


green-apd deployment should look like this: -


```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    type-two: green
  name: green-apd
spec:
  replicas: 3
  selector:
    matchLabels:
      type-two: green
      version: v1
  template:
    metadata:
      labels:
        type-two: green
        version: v1
    spec:
      containers:
        - image: kodekloud/webapp-color:v2
          name: green-apd
```


route-apd-svc service should look like this: -


```yaml
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: route-apd-svc
  name: route-apd-svc
spec:
  type: NodePort
  ports:
    - port: 8080
      protocol: TCP
      targetPort: 8080
  selector:
    version: v1
```

Now, create a deployment and service by using the kubectl create -f command: -

```bash
kubectl create -f <FILE-NAME-1>.yaml -f <FILE-NAME-2>.yaml -f <FILE-NAME-3>.yaml
```


### Evaluation details

- Is blue-apd correct (7 replicas, pod labels type-one=blue and version=v1, image v1)?

- Is green-apd correct (3 replicas, pod labels type-two=green and version=v1, image v2)?

- Is route-apd-svc a NodePort service to port 8080 selecting version=v1?

</details>



<details>
<summary><strong>Question 06 — Weight: 2/100</strong></summary>

## Question 06


**Weight: 2/100**

### Task

**SECTION: APPLICATION DEPLOYMENT**


For this question, please set the context to cluster3 by running:


```bash
kubectl config use-context cluster3
```


On `cluster3`, in the `dev-001` namespace, a web application named `news-apd` has been deployed. After it was deployed on the worker node, alerts indicated that the Pod was crashing.

- Inspect the `dev-001` namespace.
- Identify and fix the issue affecting `news-apd`.


### Solution

Run the following command to change the context: -

```bash
kubectl config use-context cluster3
```


In this task, we will use the kubectl get, kubectl describe, kubectl logs and kubectl edit commands. Here are the steps: -


To check all the resources in the specific namespaces in the cluster3, we would have to run the following command:
```bash
kubectl get all -n dev-001
```


It will list all the available resources of the dev-001 namespace.


We can see that one of the pods is in an error state. Use the kubectl describe command to get detailed information of that pod: -
```bash
kubectl describe -n dev-001 po <POD-NAME>
```


The output of the kubectl describe command includes information about the Pod's status, including its IP address, the containers running in the Pod, and their current state.
It also includes information about the Pod's configuration, such as its labels, annotations, and resource requirements.


Now, we will use the kubectl logs command to retrieve the logs of a container running in a Pod. Use the following command as follows: -
```bash
kubectl logs -n dev-001 <POD-NAME> <CONTAINER-NAME>
```


Here, <POD-NAME> is the name of the Pod in which the container is running, and <CONTAINER-NAME> is the name of the container whose logs we want to retrieve. If the Pod has only one container, we can omit the <CONTAINER-NAME> argument.


In the logs, we will see that there is a typo in the sleep command which needs to be correct. Use the kubectl edit command as follows: -
```bash
kubectl edit deploy -n dev-001 news-apd
```


After fixing the typo, press the ESC button and type :wq. This command will save the changes to the file and then quit vi editor.


Run the kubectl get command again to check the pod's status.

```bash
kubectl get pods -n dev-001
```


The pod should be running.


### Evaluation details

- Is deployment running?

</details>



<details>
<summary><strong>Question 07 — Weight: 8/100</strong></summary>

## Question 07


**Weight: 8/100**

### Task

**SECTION: APPLICATION DEPLOYMENT**
For this question, please set the context to cluster2 by running:

```bash
kubectl config use-context cluster2
```

On `student-node`, locate the Helm chart under `/opt/`. Fix the chart issues and deploy it with these specifications:

- **Release name:** `webapp-color-apd`
- **Namespace:** `frontend-apd`
- **Service type:** `NodePort`
- **Deployment replicas:** `3`
- **Chart application version (`appVersion`):** `1.20.0`
- Keep the image tag as `v1`; there is no `1.20.0` image.
**NOTE:** Make the necessary changes in `values.yaml` and `Chart.yaml` according to the specifications. Inspect the template files and fix the issues found there.


### Solution

Run the following command to change the context: -

```bash
kubectl config use-context cluster2
```

In this task, we will use the helm commands. Here are the steps: -


First, check the given namespace; if it doesn't exist, we must create it first; otherwise, it will give an error "namespaces not found" while installing the helm chart.
To check all the namespaces in the cluster2, we would have to run the following command: -

```bash
kubectl get ns
```

It will list all the namespaces. If the given namespace doesn't exist, then run the following command: -

```bash
kubectl create ns frontend-apd
```

Now, on the student-node node and go to the /opt/ directory. We have given the helm chart directory webapp-color-apd that contains templates, values files, and the chart file etc.

Update the values according to the given specifications as follows: -

a.) Update the value of the appVersion to 1.20.0 in the Chart.yaml file.

b.) Update the value of the replicaCount to 3 in the values.yaml file.

c.) Update the value of the type to NodePort in the values.yaml file.

These are the values we have to update.

Now, we will use the helm lint command to check the Helm chart because it can identify errors such as missing or misconfigured values, invalid YAML syntax, and deprecated APIs etc.

```bash
cd /opt/
```

```bash
helm lint ./webapp-color-apd/
```


If there is no misconfiguration, we will see the similar output: -

```bash
helm lint ./webapp-color-apd/
```
==> Linting ./webapp-color-apd/
```text
[INFO] Chart.yaml: icon is recommended
```

```text
1 chart(s) linted, 0 chart(s) failed
```


But in our case, there are some issues with the given templates.


Deployment apiVersion needs to be correctly written. It should be apiVersion: apps/v1.

In the service YAML, there is a typo in the template variable {{ .Values.service.name }} because of that, it's not able to reference the value of the name field defined in the values.yaml file for the Kubernetes service that is being created or updated.


Now run the following command to install the helm chart in the frontend-apd namespace: -

```bash
helm install webapp-color-apd -n frontend-apd ./webapp-color-apd
```


Use the helm ls command to list the release deployed using helm.

```bash
helm ls -n frontend-apd
```


### Evaluation details

- Is the release name set?

- Are the resources deployed on given namespace?

- Is the service type defined?

- Is the deployment scaled?

- Is the application version set?

- Are the 3 pods of webapp-color-apd ready?

</details>



<details>
<summary><strong>Question 08 — Weight: 1/100</strong></summary>

## Question 08


**Weight: 1/100**

### Task

**SECTION: SERVICES AND NETWORKING**


For this question, please set the context to cluster3 by running:


```bash
kubectl config use-context cluster3
```


In the `default` namespace:

- An existing Pod is named `pod22-ckad-svcn`.
- Create a Service named `svc22-ckad-svcn`.
- Expose the Pod through the Service on port `6335`.


**Note:** Use the imperative command for the above scenario.


### Solution

To use the cluster 3, switch the context using:

```bash
kubectl config use-context cluster3
```

To expose the pod pod22-ckad-svcn at port 6335, we can use the following imperative command.

```bash
kubectl expose pod pod22-ckad-svcn --name=svc22-ckad-svcn --port=6335
```

It will create a service with name svc22-ckad-svcn and pod will be exposed at port 6335.

### Evaluation details

- Is service svc22-ckad-svcn created?

- Is the pod exposed at port 6335?

</details>



<details>
<summary><strong>Question 09 — Weight: 8/100</strong></summary>

## Question 09


**Weight: 8/100**

### Task

**SECTION: SERVICES AND NETWORKING**


For this question, please set the context to cluster3 by running:


```bash
kubectl config use-context cluster3
```


Create a NetworkPolicy with these requirements:

- **Name:** `deny-all-svcn`
- **Namespace:** `ckad12-svcn`
- Deny all incoming (Ingress) and outgoing (Egress) traffic.


**Note:** The namespace `ckad12-svcn` does not exist. Create it before creating the NetworkPolicy.


### Solution

Create the namespace using the following command - kubectl create ns ckad12-svcn

Create the network policy in the namespace ckad12-svcn using the following manifest.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-svcn
  namespace: ckad12-svcn
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```


### Evaluation details

- Is namespace created?

- Is network Policy created?

- Does the policy select all pods and deny all ingress?

- Does the policy deny all egress?

</details>



<details>
<summary><strong>Question 10 — Weight: 8/100</strong></summary>

## Question 10


**Weight: 8/100**

### Task

**SECTION: SERVICES AND NETWORKING**
For this question, please set the context to cluster3 by running:


```bash
kubectl config use-context cluster3
```


An external webserver is running on `student-node` and is exposed on port `9999`. A Service named `external-webserver-ckad01-svcn` already exists but is not working as expected.

Fix the issue so that:

- Other Pods in `cluster3` can access the webserver through `external-webserver-ckad01-svcn`.
- The Service points to the external webserver running on `student-node`.
- The cluster nodes can reach the `student-node` IP address.


### Solution

Let's check if the webserver is working or not:


```bash
student-node ~ ➜  curl student-node:9999
...
<h1>Welcome to nginx!</h1>
...
```


Now we will check if service is correctly defined:

```text
student-node ~ ➜  kubectl describe svc external-webserver-ckad01-svcn 
Name:              external-webserver-ckad01-svcn
Namespace:         default
.
.
Endpoints:         <none> # there are no endpoints for the service
...
```


As we can see there is no endpoints specified for the service, hence we won't be able to get any output. Since we can not destroy any k8s object, let's create the endpoint manually for this service as shown below:


```bash
student-node ~ ➜  export IP_ADDR=$(ifconfig eth0 | grep 'inet ' | awk '{print $2}')
```

```bash
student-node ~ ➜ kubectl apply -f - <<EOF
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: external-webserver-ckad01-svcn
  labels:
    kubernetes.io/service-name: external-webserver-ckad01-svcn
addressType: IPv4
ports:
  - protocol: TCP
    port: 9999
endpoints:
  - addresses:
      - $IP_ADDR
EOF
```


Finally check if the curl test works now:

```bash
student-node ~ ➜  kubectl --context cluster3 run --rm  -i test-curl-pod --image=curlimages/curl --restart=Never -- curl -m 2 external-webserver-ckad01-svcn
...
<title>Welcome to nginx!</title>
...
```


### Evaluation details

- Do the service endpoints point to the student-node IP?

- Is correct port specified ?

- Can a pod in cluster3 reach the webserver through the service?

</details>



<details>
<summary><strong>Question 11 — Weight: 4/100</strong></summary>

## Question 11


**Weight: 4/100**

### Task

**SECTION: SERVICES AND NETWORKING**

For this question, please set the context to cluster2 by running:


```bash
kubectl config use-context cluster2
```


In the `default` namespace:

- Deploy a Pod named `webapp-svcn`.
- Use the `kodekloud/webapp-color` image.
- Add the label `tier=msg` to the Pod.
- Create a Service named `webapp-service-svcn`.
- Expose the application within the cluster on port `6379`.


### Solution

Switch to cluster2 :


```bash
kubectl config use-context cluster2
```


On student-node, use the command kubectl run webapp-svcn --image=kodekloud/webapp-color -l tier=msg


Now run the command: kubectl expose pod webapp-svcn --port=6379 --name webapp-service-svcn.


### Evaluation details

- Pod Name: webapp-svcn.

- Image used is kodekloud/webapp-color.

- Pod is created with label tier=msg.

- Is service webapp-service-svcn created?

- Is port 6379 configured for service?

- Is service created is of type "ClusterIP"?

- Does the service created use the right labels?

</details>



<details>
<summary><strong>Question 12 — Weight: 4/100</strong></summary>

## Question 12


**Weight: 4/100**

### Task

**SECTION: SERVICES AND NETWORKING**


For this question, please set the context to cluster1 by running:


```bash
kubectl config use-context cluster1
```


Create a Service in the `default` namespace with the following requirements:

- **Service name:** `ckad12-service`
- **Service type:** `ExternalName`
- **External name:** `8.8.8.8`
- **Service port:** `53`


### Solution

Create the service using the following manifest:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ckad12-service
spec:
  type: ExternalName
  externalName: 8.8.8.8
  ports:
    - name: http
      port: 53
      targetPort: 53
```


### Evaluation details

- Is service ckad12-service created?

- Is service of type - "ExternalName"?

- Is service configured with externalName - 8.8.8.8?

</details>



<details>
<summary><strong>Question 13 — Weight: 8/100</strong></summary>

## Question 13


**Weight: 8/100**

### Task

**SECTION: APPLICATION ENVIRONMENT, CONFIGURATION and SECURITY**
For this question, please set the context to cluster1 by running:

```bash
kubectl config use-context cluster1
```

Complete the following tasks in the `ckad17-nqoss-aecs` namespace:

- Create a Pod named `ckad17-qos-aecs-3`.
- Use the `nginx` image.
- Name the container `ckad17-qos-ctr-3-aecs`.
- Configure the Pod to use the **Burstable** Quality of Service (QoS) class.
- Retrieve the name and QoS class of every Pod in the namespace.
- Save the output to `/root/qos_status_aecs`.

Use this output format:

```text
NAME    QOS
pod-1   qos_class
pod-2   qos_class
```


### Solution

```bash
student-node ~ ➜ kubectl config use-context cluster1
Switched to context "cluster1".
```

```bash
student-node ~ ➜  cat << EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: ckad17-qos-aecs-3
  namespace: ckad17-nqoss-aecs
spec:
  containers:
  - name: ckad17-qos-ctr-3-aecs
    image: nginx
    resources:
      limits:
        memory: "200Mi"
      requests:
        memory: "100Mi"
```
EOF

```text
pod/ckad17-qos-aecs-3 created
```

```bash
student-node ~ ➜  kubectl --namespace=ckad17-nqoss-aecs get pod --output=custom-columns="NAME:.metadata.name,QOS:.status.qosClass"
NAME                QOS
```
ckad17-qos-aecs-1   BestEffort
ckad17-qos-aecs-2   Guaranteed
ckad17-qos-aecs-3   Burstable

```bash
student-node ~ ➜  kubectl --namespace=ckad17-nqoss-aecs get pod --output=custom-columns="NAME:.metadata.name,QOS:.status.qosClass" > /root/qos_status_aecs
```


### Evaluation details

- Is the pod created with the "QoS" class of 'Burstable'?

- Is the QoS class of each pod retrieved in the format mentioned?

</details>



<details>
<summary><strong>Question 14 — Weight: 4/100</strong></summary>

## Question 14


**Weight: 4/100**

### Task

**SECTION: APPLICATION ENVIRONMENT, CONFIGURATION and SECURITY**


For this question, please set the context to cluster2 by running:


```bash
kubectl config use-context cluster2
```


Create a custom resource in the `default` namespace with the following specifications:

- **Resource name:** `my-anime`
- **Kind:** `Anime`
- **Anime name:** `Death Note`
- **Episode count:** `37`


**TIP:** You may find the respective CRD with anime substring in it.


### Solution

```bash
student-node ~ ➜  kubectl config use-context cluster2
Switched to context "cluster2".
```

```bash
student-node ~ ➜  kubectl get crd | grep -i anime
```
animes.animes.k8s.io

```bash
student-node ~ ➜  kubectl get crd animes.animes.k8s.io \
                 -o json \
                 | jq .spec.versions[].schema.openAPIV3Schema.properties.spec.properties
```
{
  "animeName": {
    "type": "string"
  },
  "episodeCount": {
    "maximum": 52,
    "minimum": 24,
    "type": "integer"
  }
}

```bash
student-node ~ ➜  k api-resources | grep anime
```
animes                            an           animes.k8s.io/v1alpha1                 true         Anime

```bash
student-node ~ ➜  cat << YAML | kubectl apply -f -
 apiVersion: animes.k8s.io/v1alpha1
 kind: Anime
 metadata:
   name: my-anime
 spec:
   animeName: "Death Note"
   episodeCount: 37
YAML
```
```text
anime.animes.k8s.io/my-anime created
```

```bash
student-node ~ ➜  k get an my-anime 
NAME       AGE
```
my-anime   23s


### Evaluation details

- Are correct specifications used for custom resource?

</details>



<details>
<summary><strong>Question 15 — Weight: 2/100</strong></summary>

## Question 15


**Weight: 2/100**

### Task

**SECTION: APPLICATION ENVIRONMENT, CONFIGURATION and SECURITY**


For this question, please set the context to cluster1 by running:


```bash
kubectl config use-context cluster1
```


Create a ConfigMap with these requirements:

- **Name:** `ckad04-config-multi-env-files-aecs`
- **Namespace:** `default`
- **Source:** Environment files in `/root/ckad04-multi-cm/`.


### Solution

```bash
student-node ~ ➜  kubectl config use-context cluster1
Switched to context "cluster1".
```

```bash
student-node ~ ➜  kubectl create configmap ckad04-config-multi-env-files-aecs \
         --from-env-file=/root/ckad04-multi-cm/file1.properties \
         --from-env-file=/root/ckad04-multi-cm/file2.properties
configmap/ckad04-config-multi-env-files-aecs created
```

```bash
student-node ~ ➜  k get cm ckad04-config-multi-env-files-aecs -o yaml
apiVersion: v1
data:
  allowed: "true"
  difficulty: fairlyEasy
  exam: ckad
  modetype: openbook
  practice: must
  retries: "2"
kind: ConfigMap
metadata:
  name: ckad04-config-multi-env-files-aecs
  namespace: default
```


### Evaluation details

- Is ConfigMap created with proper configuration ?

</details>



<details>
<summary><strong>Question 16 — Weight: 8/100</strong></summary>

## Question 16


**Weight: 8/100**

### Task

**SECTION: APPLICATION ENVIRONMENT, CONFIGURATION and SECURITY**


For this question, please set the context to cluster3 by running:


```bash
kubectl config use-context cluster3
```


The required Pods and Services are already deployed in the `ckad01-db-sec` namespace. Complete the following tasks:

- Create a Secret named `ckad01-db-scrt-aecs` with these key-value pairs:
  - `DB_Host=sql01`
  - `DB_User=root`
  - `DB_Password=password123`
- Configure `ckad01-mysql-server` to load environment variables from this Secret.
- Use the Secret keys as the environment variable names in the Pod.

### Solution

```bash
student-node ~ ➜  kubectl config use-context cluster3
Switched to context "cluster3".
```

```bash
student-node ~ ➜  k get all -n ckad01-db-sec
NAME                         READY   STATUS    RESTARTS   AGE
pod/ckad01-mysql-server   1/1     Running   0          3m13s
pod/ckad01-db-pod-aecs       1/1     Running   0          3m13s
```

NAME                                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
service/ckad01-webapp-service-aecs   NodePort    10.43.190.89    <none>        8080:30080/TCP   3m13s
service/ckad01-db-svc-aecs           ClusterIP   10.43.117.255   <none>        3306/TCP         3m13s

```bash
student-node ~ ➜  kubectl create secret generic ckad01-db-scrt-aecs \
   --namespace=ckad01-db-sec \
   --from-literal=DB_Host=sql01 \
   --from-literal=DB_User=root \
   --from-literal=DB_Password=password123
secret/ckad01-db-scrt-aecs created
```

```bash
student-node ~ ➜  k get -n ckad01-db-sec pod ckad01-mysql-server -o yaml > webapp-pod-sec-cfg.yaml
```

```bash
student-node ~ ➜  vim webapp-pod-sec-cfg.yaml
```

```bash
student-node ~ ➜  cat webapp-pod-sec-cfg.yaml 
apiVersion: v1
kind: Pod
metadata:
  labels:
    name: ckad01-mysql-server
  name: ckad01-mysql-server
  namespace: ckad01-db-sec
spec:
  containers:
  - image: kodekloud/simple-webapp-mysql
    imagePullPolicy: Always
    name: webapp
    envFrom:
    - secretRef:
        name: ckad01-db-scrt-aecs
```

```bash
student-node ~ ➜  kubectl replace -f webapp-pod-sec-cfg.yaml --force 
```
pod "ckad01-mysql-server" deleted
```text
pod/ckad01-mysql-server replaced
```

```bash
student-node ~ ➜  kubectl exec -n ckad01-db-sec ckad01-mysql-server -- printenv | egrep -w 'DB_Password=password123|DB_User=root|DB_Host=sql01'
```
DB_Password=password123
DB_User=root
DB_Host=sql01


### Evaluation details

- Is the secret created with correct values ?

- Is the pod configured to use secret as env vars?

</details>



<details>
<summary><strong>Question 17 — Weight: 2/100</strong></summary>

## Question 17


**Weight: 2/100**

### Task

**SECTION: APPLICATION ENVIRONMENT, CONFIGURATION and SECURITY**


For this question, please set the context to cluster2 by running:


```bash
kubectl config use-context cluster2
```


Create a ResourceQuota with these requirements:

- **Name:** `ckad16-rqc`
- **Namespace:** `ckad16-rqc-ns`
- Enforce a limit of **one ResourceQuota** in the namespace.
- Create the namespace if it does not already exist.

Both `resourcequotas: "1"` and `count/resourcequotas: "1"` are accepted.


### Solution

```bash
student-node ~ ➜  kubectl config use-context cluster2
Switched to context "cluster2".
```

```bash
student-node ~ ➜  kubectl create namespace ckad16-rqc-ns
namespace/ckad16-rqc-ns created
```

```bash
student-node ~ ➜  cat << EOF | kubectl apply -f -
apiVersion: v1
kind: ResourceQuota
metadata:
  name: ckad16-rqc
  namespace: ckad16-rqc-ns
spec:
  hard:
    resourcequotas: "1"
```
EOF

```text
resourcequota/ckad16-rqc created
```

```bash
student-node ~ ➜  k get resourcequotas -n ckad16-rqc-ns
NAME              AGE   REQUEST               LIMIT
```
ckad16-rqc   20s   resourcequotas: 1/1   


### Evaluation details

- Is resource quota created?

</details>



<details>
<summary><strong>Question 18 — Weight: 4/100</strong></summary>

## Question 18


**Weight: 4/100**

### Task

**SECTION: APPLICATION ENVIRONMENT, CONFIGURATION and SECURITY**


For this question, please set the context to cluster2 by running:


```bash
kubectl config use-context cluster2
```


Using the Pod template at `/root/ckad08-dotfile-aecs.yaml` on `student-node`, create a Pod with these requirements:

- **Pod name:** `ckad18-secret-pod`
- **Namespace:** `ckad18-secret`
- Define a volume named `secret-volume` backed by the Kubernetes Secret `ckad18-secret-aecs`.
- Mount `secret-volume` at `/etc/secret-volume` in the container.
- Mount the volume in **read-only** mode.


### Solution

```bash
cat << 'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: ckad18-secret-pod
  namespace: ckad18-secret
spec:
  restartPolicy: Never
  volumes:
  - name: secret-volume
    secret:
      secretName: ckad18-secret-aecs
  containers:
  - name: ckad08-top-scrt-ctr-aecs
    image: registry.k8s.io/busybox
    command:
    - ls
    - "-al"
    - "/etc/secret-volume"
    volumeMounts:
    - name: secret-volume
      readOnly: true
      mountPath: "/etc/secret-volume"
EOF
```


### Evaluation details

- Is "read-only" volume created using "ckad18-secret-aecs" ?

- Is 'readonly' volumeMount used with correct path ?

</details>



<details>
<summary><strong>Question 19 — Weight: 2/100</strong></summary>

## Question 19


**Weight: 2/100**

### Task

**SECTION: APPLICATION OBSERVABILITY AND MAINTENANCE**

For this question, please set the context to cluster1 by running:


```bash
kubectl config use-context cluster1
```


Update the Pod `simple-webapp-aom` in the `default` namespace with an HTTP readiness probe:

- **Path:** `/ready`
- **Container port:** `8080`
- **Initial delay:** `15` seconds, to allow application startup time.


**Note:** You need to recreate the pod to add the readiness probe configuration.


### Solution

Use the following YAML file and create a file - for example, simple-webapp-aom.yaml:

```bash
cat <<EOF > simple-webapp-aom.yaml
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp-aom
  labels:
    name: simple-webapp-aom
spec:
  containers:
  - name: simple-webapp
    image: kodekloud/webapp-delayed-start
    ports:
    - containerPort: 8080
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 15
      periodSeconds: 5
EOF
```

To recreate the pod, run the command:

```bash
kubectl replace -f simple-webapp-aom.yaml --force
```


### Evaluation details

- Is pod simple-webapp-aom recreated with a readiness probe and Running?

- Image Name: kodekloud/webapp-delayed-start (pod recreated with the probe)

- Readiness Probe: httpGet

- Http Probe: /ready

- Http Port: 8080

- Is initialDelaySeconds 15?

</details>



<details>
<summary><strong>Question 20 — Weight: 4/100</strong></summary>

## Question 20


**Weight: 4/100**

### Task

**SECTION: APPLICATION OBSERVABILITY AND MAINTENANCE**

For this question, please set the context to cluster1 by running:


```bash
kubectl config use-context cluster1
```

A Pod manifest named `ckad-pod-busybox.yaml` is available in the `/root/` directory on `student-node`.

- Identify and correct the error in the manifest.
- Create the resource in the `default` namespace.


### Solution

You will see following error

```bash
student-node ~ ➜  kubectl create -f ckad-pod-busybox.yaml
Error from server (BadRequest): error when creating "ckad-pod-busybox.yaml": Pod in version "v1" cannot be handled as a Pod.
```

Use the following yaml file and create resource

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ckad-pod-busybox
spec:
  containers:
    - command:
        - sleep
        - "3600"
      image: busybox
      name: pods-simple-container
```


### Evaluation details

- Is the pod ckad-pod-busybox running?

- Is correct apiVersion used?

- Is image busybox?

</details>



<details>
<summary><strong>Question 21 — Weight: 4/100</strong></summary>

## Question 21


**Weight: 4/100**

### Task

**SECTION: APPLICATION OBSERVABILITY AND MAINTENANCE**

For this question, please set the context to cluster3 by running:


```bash
kubectl config use-context cluster3
```


Create a Pod in the `default` namespace with these requirements:

- **Pod name:** `ckad-probe`
- **Image:** `redis`
- Configure a liveness probe using the `exec` command `ls`.
- Set `initialDelaySeconds` to `5`.


**TIP:** - Make use of the imperative command to create the above pod.


### Solution

Using imperative command

```bash
kubectl run ckad-probe --image=redis  --dry-run=client -o yaml > ckad-probe.yaml
```


Use the following YAML file update yaml with livenessProbe

```yaml
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: redis
  name: ckad-probe
spec:
  containers:
    - image: redis
      imagePullPolicy: IfNotPresent
      name: redis
      resources: {}
      livenessProbe:
        exec:
          command:
            - ls
        initialDelaySeconds: 5
  dnsPolicy: ClusterFirst
  restartPolicy: Never
status: {}
```

To recreate the pod, run the command:

```bash
kubectl create -f ckad-probe.yaml
```


### Evaluation details

- Podname: ckad-probe

- Does the pod use the redis image?

- livenessProbe

- Command set to ls


- You are in the result page and the terminal is still alive! Therefore, reviewing your work for each question is still possible.

</details>
