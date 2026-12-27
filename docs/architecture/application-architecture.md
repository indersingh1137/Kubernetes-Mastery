Kubernetes Mastery Application Architecture
Purpose
This document defines the authoritative application architecture for the Kubernetes Maste
ry project.
The project is one continuous real-world application that progressively evolves from loca
l development into a production-oriented Kubernetes architecture.
Application Architecture
text

USER
|
v
FRONTEND
React + Vite
|
v
BACKEND
Python + FastAPI
|
v
DATABASE
PostgreSQL
AWS EC2 — Amazon Linux
│
├── Git Repository
│ └── ~/Kubernetes-Mastery
│
└── Kubernetes Cluster
│
└── kubernetes-mastery
│
└── PostgreSQL
│
├── Deployment
├── Pod
├── Service
├── Secret
└── PVC → PV
