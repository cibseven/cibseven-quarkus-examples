# CIB seven Quarkus Examples

This repository contains examples demonstrating how to use CIB seven process engine with Quarkus framework.

## Examples

### [Starter Example](starter/)

A basic Quarkus application showing:
- BPMN process deployment on startup and execution
- Service task implementation with a Java delegate
- A REST endpoint (`GET /start-process`) that starts a process instance
- Optional build of a container image and deployment to a Kubernetes cluster

**Quick start (dev mode, no Docker or Kubernetes needed):**
```bash
cd starter/
mvn quarkus:dev
# in a second terminal:
curl http://localhost:8080/start-process
```

Note: the default configuration of the starter builds a container image and deploys it to a Kubernetes cluster when you run `mvn package`. See [starter/README.md](starter/README.md) for how to build and run it locally without a cluster, and for the Kubernetes instructions.

## License

This project is licensed under the Apache 2.0 License – see the [LICENSE](LICENSE) file for details.

CIB seven uses and includes third-party dependencies published under various licenses. By downloading and using CIB seven artifacts, you agree to their terms and conditions. Refer to https://docs.cibseven.org/manual/latest/introduction/third-party-libraries/ for an overview of third-party libraries and particularly important third-party licenses we want to make you aware of.
