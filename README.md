# k8s-docker-jenkins-notes

Step-by-step notes and guides documenting my hands-on learning with Kubernetes, Docker and Jenkins. Each document covers a specific topic with commands, configurations and explanations.

## Contents

| # | Topic |
|---|-------|
| 1 | [Starting the Kubernetes Cluster](./1.%20Starting%20the%20Kubernetes%20Cluster.md) |
| 2 | [Creating my first pipeline with Jenkins](./2.%20Creating%20my%20first%20pipeline%20with%20jenkins.md) |
| 3 | [Creating a Pipeline to pull, push and deploy a Docker Container to Kubernetes](./3.%20Creating%20a%20Pipeline%20to%20pull%2C%20push%20and%20deploy%20a%20Docker%20Container%20to%20Kubernetes.md) |

## Topics Covered

- Kubernetes cluster setup (Minikube / kubeadm)
- Jenkins installation and pipeline configuration
- Dockerizing applications and pushing images to a registry
- End-to-end CI/CD: Jenkins pipeline → Docker build → Kubernetes deploy

## Purpose

These notes are written as personal learning documentation — not production-ready configs. The goal is to understand each step before automating it.

## Stack

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)