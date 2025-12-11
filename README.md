# FSCL Process Service

NOTE : THIS IS WORK IN PROGRESS !

A microservice backend to model a [process technology view](https://github.com/onouv/fscl/blob/main/doc/views/process-view/index.md) of a technical domain. The service allows users to create a general formal representation of the domain which is distributed and maintained consistently. The model is intended to be integrated with other views such as an automation or safety/reliability management view.

[See more details on the overall idea...](https://github.com/onouv/fscl/blob/main/README.md)

This is the backend service providing a REST API to a SPA web frontend. It runs as a pod in kubernetes deployment and is implemented
in Quarkus. It maintains a data model and communicates updates
as events published on a kafka backend broker. It also subscribes to events to learn about remote model updates.

## 1 PREREQUISITES

- openshift local installed
- docker installed, openshift image registry registered as insecure with docker demon

## 2 SET UP

All command line examples below assume `pwd` is in the project root directory.

### 2.1 Start Openshift Cluster

```
$: crc start

```

### 2.2 Database

Once the cluster is stabilized, run this script to build an image for a postgres database and push it to the openshift internal registry:

```
$: ./resources/database/setup
```

The script will prompt for a user name and password to be inserted into the database container. Remember these to reuse them in later steps.

### 2.3 Kafka, Kafka Connect and Debezium

Run this script to build a debezium and kafka connect docker image and push it
to the openshift local registry:

```
$: ./resources/kafka/setup
```

Following the [Debezium Kubernetes guide](https://debezium.io/documentation/reference/stable/operations/kubernetes.html), this script essentially

fetches the connector plugin

```
$: curl <https://repo1.maven.org/maven2/io/debezium/debezium-connector-postgres/3.1.0.Final/debezium-connector-postgres-3.1.0.Final-plugin>.
```

and builds and repositions a docker image

```
$: cd src/main/kubernetes/debezium
$: curl <https://repo1.maven.org/maven2/io/debezium/debezium-connector-postgres/3.1.0.Final/debezium-connector-postgres-3.1.0.Final-plugin.tar.gz> | tar xvz
$: docker build . -t rabaul/fscl-kafka-connect
$: docker push fscl-kafka-connect

```

## 3 START UP

### 3.1 Start Up Openshift Cluster

If not already running, you need to start up the local openshift k8s cluster:

```
$: crc start

```

Once the cluster is stabilized, make the oc cli available in your shell  and create a namespace to deploy into (fscl is an obvious choice but not mandatory):

```
$: eval $(crc oc-env)
$: oc create namespace fscl

```

### 3.2 Start up Database

Run this initialization script:

```
$: resources/database/startup

```

The script will prompt for namespace, user name and password and create a secret in the namespace. Make sure to use the same values as in the docker build step above.
The script will then deploy a `StatefulSet` with the database image from above and proper configurations.

### 3.3 Kafka, Kafka Connect and Debezium

Run this initialization script

```
$: ./resources/kafka/startup

```

This script essentially ... TODO

### Strimzi Operator

This constitutes the canonical way of installing / managing kafka in k8s.
shell:```
$: kubectl apply -f resources/kafka/strimzi-operator.yaml
kafka.kafka.strimzi.io/kafka-cluster created
kafkatopic.kafka.strimzi.io/process-functions created

```

#### Kafka Cluster

This sets up a single-node kafka cluster in the `fscl` namespace.

```

$: kubectl apply -f src/main/kubernetes/kafka-cluster.yaml -n kafka

```

TODO: only works for `-n kafka` namespace. Need to figure out where to apply `watchedNamespace: fscl` or `watchAnyNamespace` to the strimzi cluster operator config

#### Set up the Workloads

This sets up a debezium connect cluster, a Kafka connector to the postgres database, a role and a role binding, all in the `fscl` namespace.

```

$:kubectl apply -f ../src/main/kubernetes/debezium/debezium.yaml

```

### Build and Deploy the App

#### Build the app and deploy it to your k8s cluster

```

$: quarkus build; quarkus deploy

```

This will spin up a pod for the application as well as a NodePort service for external access.

#### Inspect the k8s setup

```

$: kubectl get pods -n fscl
NAME                               READY   STATUS    RESTARTS  ...
process-db-74c99d645d-wc874        1/1     Running   0
process-service-5d97d894bd-lkt9r   1/1     Running   0

$: kubectl get services -n fscl
NAME              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)  ...
process-db        ClusterIP   10.96.70.245    <none>        5432/TCP
process-service   NodePort    10.106.176.56   <none>        5005:31828/TCP,80:30307/TCP

$: kubectl get configmaps -n fscl
NAME                     DATA   AGE
kube-root-ca.crt         1      1d
process-db-credentials   2      1h
process-db-props         1      1h

```

### Test the deployed Enpoint

#### Retrieve the endpoint
>
> Assuming the deployment happens on a local minikube cluster. For different platforms, the services url must be retrieved according to the specific technology (kubectl normally cannot provide that information, as mapping of ports is managed by the container system)

```

$: minikube service list -n fscl
|-----------|-----------------|--------------|-----------------------------|

| NAMESPACE |      NAME       | TARGET PORT  |             URL             |
|-----------|-----------------|--------------|-----------------------------|
| fscl      | process-db      | No node port |                             |
| fscl      | process-service | debug/5005   | <http://192.168.59.117:31828> | <--- (2)
|           |                 | http/80      | <http://192.168.59.117:30307> | <--- (1)
|-----------|-----------------|--------------|-----------------------------|

```

> (1) the business endpoint  
>
> (2) Notice you can attach a debugger to the service at this endpoint  
  
#### Check the endpoint

```

$: curl <http://192.168.59.117:30307/fscl/v2/process/function/lifesign>
fscl process service function endpoint is alive.

```

# [Implementation Notes](doc/implementation-notes/index.md)
