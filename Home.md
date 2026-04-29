# Project Sentinel
Sentinel is an API gateway built with Go that handles request routing, JWT authentication, and role-based access control for backend services. The goal is to evolve it into a full cloud-native gateway with rate limiting (Redis), container orchestration (Kubernetes), and AWS deployment (EKS, Terraform).

This is a personal project built for learning. The goal is to deeply understand API gateway internals and reverse proxy mechanics rather than relying on off-the-shelf solutions.

This repository is the local development version. Redis and Kubernetes will be integrated and tested locally first, then moved to AWS infrastructure in a separate repo.