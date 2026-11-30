# k8s prep

A small practice repo for learning k8s. It has simple Node apps, their Dockerfiles, and the YAML files used to run them in k8s.

## What is here

- `express-demo` - a tiny Express app and its Dockerfile.
- `db-demo-app` - a Node app that connects to MongoDB.
- `node-file-demo` - a Node app that reads and writes a file.
- `Single Pod K8 Configs` - deployment and service YAML for one app pod.
- `Multi POD K8 Config` - YAML for the app plus a MongoDB pod.
- `Persistent Volume Files` - persistent volume and claim YAML so data is not lost when a pod restarts.
- `Kubernete.pdf` - reference notes.

## How to use it

Build an image in an app folder, for example:

```
docker build -t express-demo .
```

Then apply a config from one of the K8 folders:

```
kubectl apply -f .
```
