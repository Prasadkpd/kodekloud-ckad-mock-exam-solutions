# KodeKloud CKAD Mock Exam 08

**Pass Percentage:** 75%

This document contains the questions and solutions from CKAD Mock Exam 08.

<details>
<summary>Question 1 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION DESIGN AND BUILD

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

There is a requirement to share a volume between two containers that are running within the same pod. Use the following instructions to create the pod and related objects:

```text
- Create a pod named grape-pod-ckad06-str.
```

```text
- The main container should be named nginx and should use the nginx image and mount a volume called grape-vol-ckad06-str at path /var/log/nginx.
```

```text
- The helper/co-located container should be called busybox and can use busybox image (keep it running, for example with sleep). It can be a regular container or a native sidecar (an initContainer with restartPolicy: Always).
```
Next, mount the same volume called grape-vol-ckad06-str at the path /usr/src.

```text
- The volume should be of type emptyDir.
```

### Solution

Use below YAML to create required Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: grape-pod-ckad06-str
spec:
  containers:
  - name: nginx
    image: nginx
    volumeMounts:
    - name: grape-vol-ckad06-str
      mountPath: /var/log/nginx
  - name: busybox
    image: busybox
    command: ["/bin/sh", "-c", "sleep 10000"]
    volumeMounts:
    - name: grape-vol-ckad06-str
      mountPath: /usr/src
  volumes:
  - name: grape-vol-ckad06-str
    emptyDir: {}
```

A native sidecar is also accepted: put the busybox container under initContainers with restartPolicy: Always (same command and volume mount).

### Details / Evaluation Checklist

- Does the main container nginx use the nginx image?
- Does the nginx container mount the volume at /var/log/nginx?
- Does the busybox container (regular or native sidecar) mount the volume at /usr/src?
- Is the volume grape-vol-ckad06-str an emptyDir?
- Is the pod running with both containers ready?

</details>

<details>
<summary>Question 2 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION DESIGN AND BUILD

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

In the ckad-job namespace, create a CronJob called learning-every-minute that prints this message in the shell every minute: I am practicing for CKAD certification.

In case the container in pod failed for any reason, it should be restarted automatically.

Use busybox:1.28 image for the cronjob!

### Solution

Create a YAML file with the content as below:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  namespace: ckad-job
  name: learning-every-minute
spec:
  schedule: "*/1 * * * *"  # Runs every minute
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: learning-every-minute
            image: busybox:1.28
            imagePullPolicy: IfNotPresent
            command:
```
- /bin/sh
- -c
```bash
            - echo I am practicing for CKAD certification
          restartPolicy: OnFailure
```

Then use kubectl apply -f file_name.yaml to create the required object.

### Details / Evaluation Checklist

- Is the cronjob learning-every-minute created?
- Is the container image busybox:1.28?
- Does cronjob run required command?
- Does cronjob run every minute?
- Are failed containers restarted (restartPolicy OnFailure)?

</details>

<details>
<summary>Question 3 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION DESIGN AND BUILD

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

In the ckad-pod-design namespace, we created a pod named basic-nginx that runs the nginx:1.17 image.

Take appropriate actions to update the index.html page of this NGINX container with below value instead of default NGINX welcome page:

```text
Hello from KodeKloud!
```

NOTE: By default NGINX web server default location is at /usr/share/nginx/html which is located on the default file system of the Linux.

### Solution

Exec to the pod container and update the index.html file content:

```bash
student-node ~ ➜kubectl exec -it -n ckad-pod-design basic-nginx -- sh
# echo 'Hello from KodeKloud!' > /usr/share/nginx/html/index.html
```

Observe the result:

```bash
student-node ~ ➜  kubectl exec -it -n ckad-pod-design basic-nginx -- cat /usr/share/nginx/html/index.html
Hello from KodeKloud!
```

### Details / Evaluation Checklist

- Is pod basic-nginx running with the updated index.html?
- Is the index.html file updated properly?

</details>

<details>
<summary>Question 4 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION DESIGN AND BUILD

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

A persistent volume called app-data-pv is already created with a storage capacity of 60Mi. It's using the high-performance-sc storage class with the path /opt/high-performance-sc.

Also, a persistent volume claim named app-data-pvc has been created on this cluster. This PVC has requested 60Mi of storage from app-data-pv volume.

Resize the PVC to 100Mi and make sure the PVC is in Bound state.

Note: app-data-pv is a local volume, which cannot be expanded online, so after you raise the PVC request kubectl get pvc may still show 60Mi under CAPACITY. The PVC request must be 100Mi and the PVC must be Bound. Do not delete the PV: editing the PVC is enough.

### Solution

The storage class high-performance-sc has allowVolumeExpansion: true, so the PVC request can be raised in place:

```bash
kubectl config use-context cluster1
kubectl patch pvc app-data-pvc -p '{"spec":{"resources":{"requests":{"storage":"100Mi"}}}}'
```

(or kubectl edit pvc app-data-pvc and change storage: 60Mi to storage: 100Mi).

Check it:

```bash
kubectl get pvc app-data-pvc -o jsonpath='{.spec.resources.requests.storage} {.status.phase}{"\n"}'
```
100Mi Bound

app-data-pv is a local volume: local volumes cannot be expanded online, so CAPACITY in kubectl get pvc can still show 60Mi. Do not delete the PV or the PVC: that would lose the data on the volume.

### Details / Evaluation Checklist

- Is app-data-pvc requesting 100Mi and Bound?

</details>

<details>
<summary>Question 5 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION DESIGN AND BUILD

For this question, please set the context to cluster2 by running:

```text
kubectl config use-context cluster2
```

Create a storage class with the name database-sc as per the properties given below:

```text
- Provisioner should be kubernetes.io/azure-file,
```

```text
- reclaimPolicy should be Retain.
```

```text
- Volume expansion should be enabled.
```

### Solution

Use below YAML to create desired storage-class:

```yaml
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: database-sc
provisioner: kubernetes.io/azure-file
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

### Details / Evaluation Checklist

- Is database-sc storage class created?

</details>

<details>
<summary>Question 6 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION DEPLOYMENT

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

One application deployment called deluxe-apd got deployed on the wrong namespace. The team wants you to take the appropriate steps to deploy it on the dove-ns-8978f5ff7 namespace.

### Solution

Run the following command to change the context: -

```bash
kubectl config use-context cluster1
```

In this task, we will use the kubectl command. Here are the steps: -

Use the kubectl get command to list the deployments on all the namespaces.

```bash
kubectl get deployment -A
```

Here -A option stands for all namespaces, which displays resources from all namespaces.

Inspect the deployment name deluxe-apd from the above command output and identify which namespace it got deployed.

Use the kubectl get command to retrieves the YAML definition of a deployment named deluxe-apd and save it into a file.

```bash
kubectl get deployment deluxe-apd -n app-lox12387 -o yaml > <FILE-NAME>.yaml
```

Here -n option stands for namespace, which is used to specify the namespace.

Open the file with any text editor such as vi or nano and make the necessary changes and save it. It should look like this: -

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: deluxe-apd
  name: deluxe-apd
  namespace: dove-ns-8978f5ff7
spec:
  selector:
    matchLabels:
      app: deluxe-apd
  template:
    metadata:
      labels:
        app: deluxe-apd
    spec:
      containers:
      - image: nginx:1.23
        imagePullPolicy: IfNotPresent
        name: nginx-deluxe-apd
```

Before deploying on the given namespace, list the namespaces if it exists or not.

```bash
kubectl get ns
```

If it's not exist, then create the namespace first with the following command: -

```bash
kubectl create ns dove-ns-8978f5ff7
```

Now, deploy the resource with the following command:

```bash
kubectl create -f <FILE-NAME>.yaml
```

The above command will deploy the resource in the given namespace.

### Details / Evaluation Checklist

- Is app deployed on the correct ns?

</details>

<details>
<summary>Question 7 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION DEPLOYMENT

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

In the dev-apd namespace, one of the developers has performed a rolling update and upgraded the application to a newer version. But somehow, application pods are not being created.

To regain the working state, rollback the application to the previous version.

After rolling the deployment back, on the cluster1-controlplane node, save the image currently in use to the /root/records/rolling-back-record.txt file and increase the replica count to 4.

You can SSH into the cluster1 using ssh cluster1-controlplane command.

### Solution

Run the following command to change the context: -

```bash
kubectl config use-context cluster1
```

In this task, we will use the kubectl describe, kubectl get, kubectl rollout and kubectl scale commands. Here are the steps: -

First check the status of the pods: -
```bash
kubectl get pods -n dev-apd
```

One of the pods is in an error state. By using the kubectl describe command. We can see that there is an issue with the image.

We can check the revision history of a deployment by using the kubectl history command as follows: -

```bash
kubectl rollout history -n dev-apd deploy webapp-apd
```

Inspect the revision in detail as follows: -

```bash
kubectl rollout history -n dev-apd deploy webapp-apd --revision=2
```

We found that the image issue happened because of the wrong image tag, and the previous image was correct. As a quick fix, we need to roll back to the previous revision. Use the kubectl rollout command: -

```bash
kubectl rollout undo -n dev-apd deploy webapp-apd
```

After successful rolling back, inspect the updated image: -

```bash
kubectl describe deploy -n dev-apd webapp-apd | grep -i image
```

On the Controlplane node, save the image name to the given path /root/records/rolling-back-record.txt: -

```bash
ssh cluster1-controlplane
```

```bash
echo "kodekloud/webapp-color" > /root/records/rolling-back-record.txt
```

If the records directory is absent, use the mkdir command to create this directory.

NOTE: - To exit from any node, type exit on the terminal or press CTRL + D.

And increase the replica count to the 4 with help of kubectl scale command: -

```bash
kubectl scale deploy -n dev-apd webapp-apd --replicas=4
```

Verify it by running the command: kubectl get deploy -n dev-apd

### Details / Evaluation Checklist

- Is rolling back successful?
- Is the Image saved to a file?
- Is the deployment scaled?

</details>

<details>
<summary>Question 8 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION DEPLOYMENT

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

On cluster1, a new deployment called cube-alpha-apd has been created in the alpha-ns-apd namespace using the image kodekloud/webapp-color:v2. This deployment will test a newer version of the alpha app.

Configure the deployment in such a way that the alpha-apd-service service routes less than 40% of traffic to the new deployment.

NOTE: - Do not increase the replicas of the ruby-alpha-apd deployment.

### Solution

Run the following command to change the context: -

```bash
kubectl config use-context cluster1
```

In this task, we will use the kubectl command. Here are the steps: -

The cube-alpha-apd and ruby-alpha-apd deployment has 5-5 replicas. The alpha-apd-service service now routes traffic to 10 pods in total (5 replicas on the ruby-alpha-apd deployment and 5 replicas from cube-alpha-apd deployment).

Use the kubectl get command to list the following deployments: -

```bash
kubectl get deploy -n alpha-ns-apd
```

Since the service distributes traffic to all pods equally, in this case, approximately 50% of the traffic will go to cube-alpha-apd deployment.

To reduce this below 40%, scale down the pods on the cube-alpha-apd deployment to the minimum to 2.

```bash
kubectl scale deployment --replicas=2 cube-alpha-apd -n alpha-ns-apd
```

Once this is done, only ~40% of traffic should go to the v2 version.

### Details / Evaluation Checklist

- Is deployment configured correctly?

</details>

<details>
<summary>Question 9 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION DEPLOYMENT

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

On cluster1, in the marketing-ns namespace, one of the interns deployed one web application called monitoring-agent.

After successfully deploying on the worker node, we start getting alerts about the pod crashing.

We want you to inspect the marketing-ns namespace and fix those issues.

### Solution

Run the following command to change the context: -

```bash
kubectl config use-context cluster1
```

In this task, we will use the kubectl get, kubectl describe, kubectl logs and kubectl edit commands. Here are the steps: -

To check all the resources in the specific namespaces in the cluster1, we would have to run the following command:
```bash
kubectl get all -n marketing-ns
```

It will list all the available resources of the marketing-ns namespace.

We can see that one of the pods is in an error state. Use the kubectl describe command to get detailed information of that pod: -
```bash
kubectl describe -n marketing-ns po <POD-NAME>
```

The output of the kubectl describe command includes information about the Pod's status, including its IP address, the containers running in the Pod, and their current state.
It also includes information about the Pod's configuration, such as its labels, annotations, and resource requirements.

Now, we will use the kubectl logs command to retrieve the logs of a container running in a Pod. Use the following command as follows: -
```bash
kubectl logs -n marketing-ns <POD-NAME> <CONTAINER-NAME>
```

Here, <POD-NAME> is the name of the Pod in which the container is running, and <CONTAINER-NAME> is the name of the container whose logs we want to retrieve. If the Pod has only one container, we can omit the <CONTAINER-NAME> argument.

In the logs, we will see that there is a typo in the sleep command which needs to be correct. Use the kubectl edit command as follows: -
```bash
kubectl edit deploy -n marketing-ns monitoring-agent
```

After fixing the typo, press the ESC button and type :wq. This command will save the changes to the file and then quit vi editor.

Run the kubectl get command again to check the pod's status.

```bash
kubectl get pods -n marketing-ns
```

The pod should be running.

### Details / Evaluation Checklist

- Is deployment running?

</details>

<details>
<summary>Question 10 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION DEPLOYMENT

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

We have deployed two applications called alpha-color-app and beta-color-app on the default namespace using the kodekloud/webapp-color:v1 and kodekloud/webapp-color:v2.

We have done all the tests and do not want alpha-color-app deployment to receive traffic from the frontend-service service anymore. So, route all the traffic to another existing deployment.

Do change the service specifications to route traffic to the beta-color-app deployment.

You can test the application from the terminal by running the curl command with the following syntax: -

```text
curl http://cluster1-controlplane:NODE-PORT
<!doctype html>
<title>Hello from Flask</title>
```
...
```text
  <h2>
```
Application Version: v2
```text
  </h2>
```

As shown above, we will get the Application Version: v2 in the output.

### Solution

Run the following command to change the context: -

```bash
kubectl config use-context cluster1
```

In this task, we will use the kubectl command. Here are the steps: -

Use the kubectl get command to list all the given resources: -

```bash
kubectl get deploy,svc -n default
```

Identify the created deployment and service names.

Now, check the label used in the service selector field for the deployment named beta-color-app.

```bash
kubectl describe service frontend-service
```

Check the labels for the deployment named beta-color-app deployment: -

```bash
kubectl get deploy beta-color-app -oyaml
```

Update the selector label of the service.

```bash
kubectl edit service frontend-service
```

By default, it will open a VI editor. After updating the selector labels. Press ESC and type :wq. It will save the changes and quit the editor.

### Details / Evaluation Checklist

- Is the application passed the test?
- Is the service updated?

</details>

<details>
<summary>Question 11 — Weight: 8/100</summary>

### Task

SECTION: SERVICES AND NETWORKING

For this question, please set the context to cluster3 by running:

```text
kubectl config use-context cluster3
```

A new payment service has been introduced. Since it is a sensitive application, it is deployed in its own namespace critical-space. Inspect the resources and service created.

You are requested to make the new application available at /pay. Create an ingress resource named ingress-ckad09-svcn for the payment application to make it available at /pay

Identify and implement the best approach to making this application available on the ingress controller and test to make sure its working. Look into annotations: rewrite-target as well.

Note: The ingress controller in this cluster is Traefik (Kubernetes Ingress NGINX provider); it serves the nginx IngressClass and understands nginx.ingress.kubernetes.io annotations.

### Solution

Switch to Cluster3 using the following:

```bash
kubectl config use-context cluster3
```

Solution manifest file to create a new ingress service to make the application available at /pay as follows:

```yaml
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-ckad09-svcn
  namespace: critical-space
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - http:
      paths:
      - path: /pay
        pathType: Prefix
        backend:
          service:
            name: pay-service
            port:
              number: 8282
```

### Details / Evaluation Checklist

- Is ingress ingress-ckad09-svcn created?
- Is ingress configured for service pay-service?
- is the correct port configured?

</details>

<details>
<summary>Question 12 — Weight: 8/100</summary>

### Task

SECTION: SERVICES AND NETWORKING

For this question, please set the context to cluster3 by running:

```text
kubectl config use-context cluster3
```

Create a Deployment named ckad15-depl-svcn with "two replicas" of nginx image and expose it using a service named ckad15-service-svcn.

Please be noted that service needs to be accessed from both inside and outside the cluster (use port 30085).

Create the service in the default namespace.

### Solution

The following manifest can be used to create an deployment ckad15-depl-svcn with nginx image and 2 replicas.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ckad15-depl-svcn
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
```

To access from outside the cluster, we use nodeport type of service.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ckad15-service-svcn
spec:
  selector:
    app: nginx
  type: NodePort
  ports:
    - name: http
      port: 80
      targetPort: 80
      nodePort: 30085
```

### Details / Evaluation Checklist

- Is deployment ckad15-depl-svcn created?
- Is service ckad15-service-svcn created?
- Is service accessible from outside the cluster?

</details>

<details>
<summary>Question 13 — Weight: 8/100</summary>

### Task

SECTION: SERVICES AND NETWORKING

For this question, please set the context to cluster3 by running:

```text
kubectl config use-context cluster3
```

For this scenario, create a deployment named authentication-deployment using the image kodekloud/webapp-color with 3 replicas.

Expose the authentication-deployment with service named authentication-service on port 31638 on the nodes of the cluster.

Note: The web application listens on port 8080.

### Solution

Switch to cluster3 :

```bash
kubectl config use-context cluster3
```

On student-node, use the command: kubectl create deployment  authentication-deployment --image=kodekloud/webapp-color --replicas=3

Now we can run the command: kubectl expose deployment authentication-deployment --type=NodePort --port=8080 --name=authentication-service --dry-run=client -o yaml > authentication-service.yaml to generate a service definition file.

Now, in generated service definition file add the nodePort field with the given port number under the ports section and create a service.

### Details / Evaluation Checklist

- Is deployment name authentication-deployment?
- Is the Image kodekloud/webapp-color used?
- Does deployment has 3 replicas?
- Is service authentication-service created?
- Is service is of type "NodePort"?
- Does service has 3 Endpoints?
- Is service configured for port 8080?
- Does service use NodePort 31638?

</details>

<details>
<summary>Question 14 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION ENVIRONMENT, CONFIGURATION and SECURITY

For this question, please set the context to cluster2 by running:

```text
kubectl config use-context cluster2
```

In the ckad13-ns-sa-aecs namespace, configure the ckad13-nginx-pod-aecs Pod to include a projected volume named vault-token. Mount the service account token to the container at /var/run/secrets/tokens, with an expiration time of 9000 seconds.

Additionally, set the intended audience for the token to vault and path to vault-token.

### Solution

```bash
student-node ~ ➜  kubectl config use-context cluster2
```
Switched to context "cluster2".

```bash
student-node ~ ➜  k get po -n ckad13-ns-sa-aecs ckad13-nginx-pod-aecs -o yaml > ckad-pro-vol.yaml
```

```bash
student-node ~ ➜  cat ckad-pro-vol.yaml
apiVersion: v1
kind: Pod
metadata:
  name: ckad13-nginx-pod-aecs
  namespace: ckad13-ns-sa-aecs
spec:
  containers:
  - image: nginx
    imagePullPolicy: Always
    name: nginx
```
.
.
.
```bash
   volumeMounts:                              # Added
    - mountPath: /var/run/secrets/tokens       # Added
      name: vault-token                        # Added
```
.
.
.
```bash
  serviceAccount: ckad13-sa-aecs
  serviceAccountName: ckad13-sa-aecs
  volumes:
  - name: vault-token                   # Added
    projected:                          # Added
      sources:                          # Added
      - serviceAccountToken:            # Added
          path: vault-token             # Added
          expirationSeconds: 9000       # Added
          audience: vault               # Added
```

```bash
student-node ~ ➜  k replace -f ckad-pro-vol.yaml --force
```
pod "ckad13-nginx-pod-aecs" deleted
```bash
pod/ckad13-nginx-pod-aecs replaced
```

### Details / Evaluation Checklist

- Is a "projected volume" ?
- Is volume configured correctly ?
- Is volume mounted correctly ?

</details>

<details>
<summary>Question 15 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION ENVIRONMENT, CONFIGURATION and SECURITY

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

Create a Kubernetes Pod named ckad16-memory-aecs, with a container named ckad16-memory-ctr-aecs running the polinux/stress image, and configure it to use the following specifications:

Command: stress
Arguments: ["--vm", "1", "--vm-bytes", "15M", "--vm-hang", "1"]
Requested memory: 10Mi
Memory limit: 20Mi

### Solution

```bash
student-node ~ ➜  kubectl config use-context cluster1
```
Switched to context "cluster1".

```bash
student-node ~ ➜  cat << EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: ckad16-memory-aecs
spec:
  containers:
  - name: ckad16-memory-ctr-aecs
    image: polinux/stress
    resources:
      requests:
        memory: "10Mi"
      limits:
        memory: "20Mi"
    command: ["stress"]
    args: ["--vm", "1", "--vm-bytes", "15M", "--vm-hang", "1"]
EOF
```

```bash
pod/ckad16-memory-aecs created
```

### Details / Evaluation Checklist

- Is correct container name and image used?
- Is correct command used ?
- Is correct argument used ?
- Is "request" and "limit" for memory configured ?

</details>

<details>
<summary>Question 16 — Weight: 2/100</summary>

### Task

SECTION: APPLICATION ENVIRONMENT, CONFIGURATION and SECURITY

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

Create a ResourceQuota called ckad19-rqc-aecs in the namespace ckad19-rqc-ns-aecs and enforce a limit of one ResourceQuota for the namespace. Create the namespace if it does not exist.

Both resourcequotas: "1" and count/resourcequotas: "1" are accepted.

### Solution

```bash
student-node ~ ➜  kubectl config use-context cluster1
```
Switched to context "cluster1".

```bash
student-node ~ ➜  kubectl create namespace ckad19-rqc-ns-aecs
namespace/ckad19-rqc-ns-aecs created
```

```bash
student-node ~ ➜  cat << EOF | kubectl apply -f -
apiVersion: v1
kind: ResourceQuota
metadata:
  name: ckad19-rqc-aecs
  namespace: ckad19-rqc-ns-aecs
spec:
  hard:
    resourcequotas: "1"
EOF
```

```bash
resourcequota/ckad19-rqc-aecs created
```

```bash
student-node ~ ➜  k get resourcequotas -n ckad19-rqc-ns-aecs
NAME              AGE   REQUEST               LIMIT
```
ckad19-rqc-aecs   20s   resourcequotas: 1/1

### Details / Evaluation Checklist

- Is resource quota created?

</details>

<details>
<summary>Question 17 — Weight: 2/100</summary>

### Task

SECTION: APPLICATION ENVIRONMENT, CONFIGURATION and SECURITY

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

Update the web container for the co-located containers pod ckad05-multi-pod-aecs in the namespace ckad05-securityctx-aecs so that all the processes run with user ID 1002 for web container.

Note: Make only the necessary changes. Do not modify fields such as name or image of the pod.

### Solution

```bash
student-node ~ ➜  kubectl config use-context cluster1
```
Switched to context "cluster1".

```bash
student-node ~ ➜  k get pods -n ckad05-securityctx-aecs
NAME                    READY   STATUS    RESTARTS   AGE
```
ckad05-multi-pod-aecs   2/2     Running   0          2m47s

```bash
student-node ~ ➜  k exec -i -n ckad05-securityctx-aecs ckad05-multi-pod-aecs -c web -- id
uid=1001 gid=0(root) groups=0(root)
```

```bash
student-node ~ ➜  k get pods -n ckad05-securityctx-aecs ckad05-multi-pod-aecs -o yaml > security-ctx-web.yaml
```

```bash
student-node ~ ➜  vim security-ctx-web.yaml
```

```bash
student-node ~ ➜  cat security-ctx-web.yaml
apiVersion: v1
kind: Pod
metadata:
  name: ckad05-multi-pod-aecs
  namespace: ckad05-securityctx-aecs
spec:
  securityContext:
    runAsUser: 1001
  containers:
  -  image: ubuntu
     name: web
     securityContext:
      runAsUser: 1002
     command: ["sleep", "5000"]
  -  image: ubuntu
     name: sidecar
     command: ["sleep", "5000"]
```

```bash
student-node ~ ➜ k replace -f security-ctx-web.yaml --force
```
pod "ckad05-multi-pod-aecs" deleted
```bash
pod/ckad05-multi-pod-aecs replaced
```

```bash
student-node ~ ➜  k exec -i -n ckad05-securityctx-aecs ckad05-multi-pod-aecs -c web -- id
uid=1002 gid=0(root) groups=0(root)
```

```bash
student-node ~ ➜  k exec -i -n ckad05-securityctx-aecs ckad05-multi-pod-aecs -c sidecar -- id
uid=1001 gid=0(root) groups=0(root)
```

### Details / Evaluation Checklist

- Is the "web" container configured correctly ?

</details>

<details>
<summary>Question 18 — Weight: 8/100</summary>

### Task

SECTION: APPLICATION ENVIRONMENT, CONFIGURATION and SECURITY

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

Create a service account named chatbot-service-account in the namespace ckad18-research-ns.

Grant the service account get and list permissions to access all resources within the namespace using a Role named chatbot-service-role.

Also bind the Role to the service account using a RoleBinding named chatbot-service-rolebinding, restricting the access to the ckad18-research-ns namespace only.

Note: If the resources do not exist, please create them as well.

### Solution

```bash
student-node ~ ➜  kubectl config use-context cluster1
```
Switched to context "cluster1".

```bash
student-node ~ ➜  kubectl create ns ckad18-research-ns
namespace/ckad18-research-ns created
```

```bash
student-node ~ ➜  kubectl create serviceaccount chatbot-service-account -n ckad18-research-ns
serviceaccount/chatbot-service-account created
```

```bash
student-node ~ ➜  kubectl create role chatbot-service-role --namespace=ckad18-research-ns --verb=get,list --resource=*
role.rbac.authorization.k8s.io/chatbot-service-role created
```

```bash
student-node ~ ➜  kubectl create rolebinding chatbot-service-rolebinding \
```
--role=chatbot-service-role \
--serviceaccount=ckad18-research-ns:chatbot-service-account \
--namespace=ckad18-research-ns
```bash
rolebinding.rbac.authorization.k8s.io/chatbot-service-rolebinding created
```

### Details / Evaluation Checklist

- Is service account created?
- Are roles created correctly?
- Is correct role defined for rolebinding?
- Is correct Service account specified for rolebinding?

</details>

<details>
<summary>Question 19 — Weight: 8/100</summary>

### Task

SECTION: APPLICATION OBSERVABILITY AND MAINTENANCE

For this question, please set the context to cluster2 by running:

```text
kubectl config use-context cluster2
```

A manifest file located at /root/ckad-flash89.yaml on host student-node. Which can be used to create a multi-containers pod.

There are issues with the manifest file, preventing resource creation. Identify the errors, fix them and create resource.

Keep the flash-logs volume mounted in both containers: the busybox container at /usr/src and the nginx container at the nginx log directory.

### Solution

Set context to cluster2

use the kubectl create command we will see following error.

```bash
kubectl create -f ckad-flash89.yaml
error: resource mapping not found for name: "ckad-flash-89" namespace: "" from "ckad-flash89.yaml": no matches for kind "Pod" in version "V1"
```
ensure CRDs are installed first

about error shows us there is something wrong with apiVersion. So change it v1 and try again. and check status.

```bash
kubectl get pods
NAME            READY   STATUS             RESTARTS      AGE
```
ckad-flash89-aom   1/2     CrashLoopBackOff   3 (39s ago)   93s

Now check for reason using

```bash
kubectl describe pod ckad-flash89-aom
```

we will see that there is problem with nginx container

open yaml file and check in spec -> nginx container you can see error with mountPath --> mountPath: "/var/log" change it to mountPath: /var/log/nginx and apply changes.

### Details / Evaluation Checklist

- Pod status
- Used correct apiVersion
- Configured correct mount path

</details>

<details>
<summary>Question 20 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION OBSERVABILITY AND MAINTENANCE

Identify the Kubernetes API resources that correspond to api_version=authorization.k8s.io/v1 by utilizing the kubectl command line interface. Store the results in the file /root/api-version.txt on the student node, ensuring that no headers are included in the output.

Only the resources of the authorization.k8s.io group, not rbac.authorization.k8s.io. Any output format is accepted (default columns, -o name or only the names), one resource per line.

### Solution

Use the following command to get details:

```bash
kubectl api-resources --api-group=authorization.k8s.io --no-headers > /root/api-version.txt
```

```bash
kubectl api-resources | grep authorization.k8s.io/v1 also lists the rbac.authorization.k8s.io/v1 resources (roles, rolebindings, …), which are a different API group.
```

### Details / Evaluation Checklist

- Does the file list exactly the 4 authorization.k8s.io/v1 resources, without headers?

</details>

<details>
<summary>Question 21 — Weight: 4/100</summary>

### Task

SECTION: APPLICATION OBSERVABILITY AND MAINTENANCE

For this question, please set the context to cluster1 by running:

```text
kubectl config use-context cluster1
```

View the metrics (CPU and memory) of the node cluster1-node02 and save them to the /root/cluster1-metrics file on the student node. The file must contain the node name, its CPU usage and its memory usage (for example the output of kubectl top node).

### Solution

Use the following command to get details:

```bash
kubectl config use-context cluster1
kubectl top node cluster1-node02 > /root/cluster1-metrics
```

### Details / Evaluation Checklist

- Does /root/cluster1-metrics contain the node name, CPU and memory?
- You are in the result page and the terminal is still alive! Therefore, reviewing your work for each question is still possible.

</details>
