# CIB seven Quarkus - Starter Example

This is a simple Quarkus application that demonstrates BPMN process execution using CIB seven process engine.

## What's included

- **BPMN Process** (`src/main/resources/process.bpmn`): A simple process with start → service task → end
- **Service Delegate** (`ServiceDelegate.java`): Java delegate that executes during the service task and logs a message
- **Process Starter** (`ProcessStarterResource.java`): REST endpoint `GET /start-process` that starts a process instance
- **Process Deployer** (`ProcessDeployer.java`): Deploys the BPMN process on startup (observes the Quarkus `StartupEvent`, with duplicate filtering)
- **Configuration** (`src/main/resources/application.properties`): An in-memory H2 database (data is lost on restart), engine settings, and the container image and Kubernetes settings described below

## Prerequisites

- Java 17 or later
- Maven 3.8+
- For the Kubernetes deployment only: Docker, kind and kubectl (see [Running on Kubernetes (kind)](#running-on-kubernetes-kind))

## Important: what the default configuration does

`application.properties` enables the container image build and the Kubernetes deployment in the default profile:

```properties
quarkus.container-image.build=true
quarkus.container-image.push=false
quarkus.kubernetes.deploy=true
quarkus.kubernetes.namespace=default
```

As a result, a plain `mvn package` (or `mvn install`) does more than build the application. It also:

- builds the container image `cibseven/quarkus-starter-example:latest` with Jib into your local Docker daemon (the image is not pushed to a registry), and
- deploys the generated Kubernetes manifests to the cluster of your **current kubectl context**, namespace `default`.

Make sure your current kubectl context points to a cluster you want to deploy to, or disable these steps as shown in [Production Mode](#production-mode). Dev mode (`mvn quarkus:dev`) and `mvn compile` do not build an image and do not deploy anything.

## Building

From the project root:

```bash
mvn clean compile -pl starter
```

Or from the `starter/` directory:

```bash
mvn clean compile
```

## Running Locally

### Development Mode (with hot reload)

```bash
mvn quarkus:dev -pl starter
```

Or from the `starter/` directory:

```bash
mvn quarkus:dev
```

### Production Mode

Build the application without the container image build and without the Kubernetes deployment, then run it:

```bash
mvn clean package -pl starter -Dquarkus.container-image.build=false -Dquarkus.kubernetes.deploy=false
java -jar starter/target/quarkus-app/quarkus-run.jar
```

The Kubernetes manifests are still generated into `starter/target/kubernetes/`, but nothing is applied to a cluster.

## Testing the Application

Once running (default port 8080), start a process instance:

```bash
curl http://localhost:8080/start-process
```

The response contains the ID of the new process instance. The service task executes the `ServiceDelegate`, which logs `Service Task executed in CIB Seven!`. The process ends right after the service task.

This is the only HTTP endpoint of the example. The engine REST API and health endpoints (`/q/health`) are not included.

## Running on Kubernetes (kind)

This application is configured for Kubernetes deployment using Quarkus's built-in Kubernetes extension (`quarkus-kubernetes`) and Jib (`quarkus-container-image-jib`). The settings are in the default profile of `application.properties`; there is no separate Quarkus profile for Kubernetes.

The commands below are run from the `starter/` directory.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running
- [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) installed
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed

### Quick Start

1. **Create kind cluster (if not exists):**
   ```bash
   kind create cluster --name cibseven-local
   ```

   This also switches your current kubectl context to `kind-cibseven-local`. Check it with `kubectl config current-context` before the next step, because the deployment goes to the current context.

2. **Build and deploy to Kubernetes:**
   ```bash
   mvn clean package
   ```

   With the default configuration this single command will:
   - Build the application
   - Create the container image `cibseven/quarkus-starter-example:latest` in your local Docker daemon using Jib
   - Generate Kubernetes manifests (`target/kubernetes/`)
   - Apply them to the cluster of your current kubectl context, namespace `default`

   The deployment uses `imagePullPolicy: Never`, so the pod cannot start until the image is available inside the kind cluster (next step).

3. **Load image into kind cluster:**
   ```bash
   kind load docker-image cibseven/quarkus-starter-example:latest --name cibseven-local
   kubectl rollout restart deployment starter
   ```

4. **Verify deployment:**
   ```bash
   kubectl get pods -l app.kubernetes.io/name=starter
   kubectl get svc -l app.kubernetes.io/name=starter
   ```

5. **Access the application:**
   ```bash
   kubectl port-forward service/starter 8080:8080
   ```

6. **Test the application:**
   ```bash
   curl http://localhost:8080/start-process
   ```

   Or test directly inside the pod:
   ```bash
   kubectl exec -it deployment/starter -- curl localhost:8080/start-process
   ```

7. **View logs:**
   ```bash
   kubectl logs -l app.kubernetes.io/name=starter
   ```

### Cleanup

To remove the deployment:
```bash
kubectl delete deployment,service -l app.kubernetes.io/name=starter
```

To delete the kind cluster:
```bash
kind delete cluster --name cibseven-local
```

## Process Details

The BPMN process (`process.bpmn`) contains:
- **Process ID**: `process`
- **Service Task**: Uses delegate expression `#{serviceDelegate}`
- **History TTL**: 1 day

The `ServiceDelegate` only logs a message. It does not read or set process variables.
