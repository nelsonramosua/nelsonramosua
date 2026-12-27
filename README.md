<div align="center">

# Nelson Ramos

Computer Engineering student at Universidade de Aveiro (LECI, 2024–2027).  
Focused on DevOps/SRE, infrastructure and low-level software development.

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nelsonrocharamos/)
[![University](https://img.shields.io/badge/UAveiro-LECI-003DA5?style=flat&logo=academia&logoColor=white)](https://www.ua.pt/)
[![IT](https://img.shields.io/badge/Instituto_de_Telecomunicações-00558C?style=flat&logoColor=white)](https://www.it.pt/)
[![English C1](https://img.shields.io/badge/English-C1_Advanced-8B0000?style=flat&logo=britishcouncil&logoColor=white)](https://credentials.britishcouncil.org/8859dfbd-536b-4795-a296-d4aa7d458980)

<br>

🇵🇹 Portugal
</div>

---

## About

Computer Engineering student at **Universidade de Aveiro** (LECI, 2024–2027), with a strong focus on **DevOps / SRE / Infrastructure** and **low-level software development**.

I've built a solid foundation in C - data structures, manual memory management and performance-oriented design - and I'm actively deepening my knowledge of CI/CD pipelines, containerisation, cloud infrastructure, infrastructure-as-code, and observability. \
I enjoy working at the boundary between systems programming and automation: writing code that runs fast and pipelines that ship reliably.

I'm curious, problem-driven, and looking to grow inside teams where I can both contribute and learn from experienced engineers.

---

## Research — Instituto de Telecomunicações (IT), Aveiro

Researcher at IT, Embedded Systems group, since July 2026. I work on **roadside 3D LiDAR perception**
for Open Road Tolling, in a project with A-to-Be (BRISA Group), and manage the group's infrastructure.

**What I do:**
- **Detection:** training and evaluating 3D object detectors (SECOND, PV-RCNN, Voxel R-CNN, CenterPoint) on infrastructure-mounted LiDAR, with transfer learning from public roadside datasets and cross-dataset ground-truth sampling for rare classes (motorcycles, heavy vehicles).
- **Tracking:** multi-object 3D tracking (Kalman filter, AB3DMOT-style) tuned for motorway traffic, with trigger-line events and predictive publication to meet a 25 ms latency target.
- **Real-time systems:** a two-sensor pipeline on one GPU (Ouster OS1, passive UDP) that publishes tracks and events over MQTT, packaged for Docker and K3s.
- **Infrastructure:** I manage the group's **Proxmox** cluster — provisioning VMs/LXC containers and keeping services up — and automate it with Ansible/Terraform.
- **Data and evaluation:** semi-automatic annotation from the tolling system's records, leak-free splits, and validation against the gantry log on thousands of vehicles.
- **Experiments in LiDAR data compression** for fixed sensors.

**Tools:** `Python` `PyTorch` `OpenPCDet` `Open3D` `NumPy/SciPy` `Ouster SDK` `MQTT` `Proxmox` `Docker` `K3s/Kubernetes` `Ansible` `Terraform` `GitLab CI` `Xtreme1`

**Open data:** a roadside LiDAR dataset of free-flowing motorway traffic at a tolling gantry (Zenodo, with a Data in Brief article) is in preparation.

---

## Tech Stack & Expertise

| Domain | Tools & Technologies |
| :--- | :--- |
| **Languages** | `C` - `Go` - `Rust`, `Python` - `Bash` - `C++` |
| **Systems** | `Linux` - `cgroups v2` - `namespaces` - `systemd` - `sockets` |
| **Infrastructure** | `Terraform` - `Ansible` - `Proxmox` - `AWS (EC2, VPC, Route53, NAT)` - `OCI` |
| **Observability** | `Prometheus` - `Grafana` - `Alertmanager` |
| **DevOps** | `GitHub Actions` - `Kubernetes` - `Docker` - `CI/CD Pipelines` |
| **ML / Research** | `PyTorch` - `OpenPCDet` - `Open3D` - `NumPy/SciPy` - `MQTT` |
| **Build & Tooling** | `Make` - `CMake` - `GCC/Clang` - `Valgrind` - `GDB` |
| **Quality & Sec** | `cppcheck` - `gosec` - `Trivy` - `CodeQL` - `race detector` |

---

## Featured Projects

### [Forge](https://github.com/nelsonramosua/Forge) - Self-Hosted PaaS

A deployment platform built from scratch. Push to GitHub -> app live at its own HTTPS subdomain. No Docker, no Kubernetes, no third-party platform.

**Infrastructure & operations:**
- Terraform stacks for AWS and OCI: VPC/VCN, public/private subnets, NAT gateway, EC2, Route53, scoped security groups. Workers in private subnets with no public IP.
- Ansible bootstraps both hosts: compiles from source, renders ansible-vault-encrypted env files, manages systemd units for all services.
- Caddy as a dynamic reverse proxy — routes and TLS certificates provisioned automatically per subdomain on every deploy via its JSON Admin API.
- Prometheus + Grafana + Alertmanager for observability, with a custom Go metrics exporter per worker node.
- Automatic rollback on health check failure. Graceful process lifecycle (SIGTERM -> grace -> SIGKILL). cgroup v2 + Linux namespace isolation.

**System design:**
- Control plane in Go: HMAC-SHA256 webhook validation, task scheduler, SQLite WAL state, AES-256-GCM secrets vault, SSE log streaming.
- Worker agent in C11: poll-driven task execution, hand-rolled HTTP client, custom recursive-descent JSON parser, Linux user/PID/mount namespaces, no container runtime.
- **Launcher in Rust**: privileged broker that puts each app under its own UID, cgroup and Linux namespaces — the sandbox boundary between apps.
- CI: Go vet/lint/race detector, strict C compilation, gosec, Trivy, CodeQL, Terraform validate, Ansible lint, E2E tests.
Live at [nforge.space](https://nforge.space) - Admin console at [admin.nforge.space](https://admin.nforge.space).

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)

### [miniAI](https://github.com/nelsonramosua/miniAI) — OCR Engine from Scratch in C

Reads text in screenshots and photos (English and Portuguese), with neural networks built in pure C — zero ML library dependencies.

- Feed-forward network and CNN, backpropagation, ReLU/Softmax, L2 regularisation, gradient clipping.
- CTC decoding and a language model for full-text recognition, not just isolated characters.
- Custom **arena allocator** for high-performance memory management.
- PNG image pipeline with automatic character segmentation.
- **98%+ accuracy** on digit/alphanumeric recognition (62 classes).
- **Try it in the browser** — compiled to WebAssembly, images never leave your machine.
- CI/CD on Linux + macOS, Docker Hub releases, GitHub Pages docs.

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

### [TSP Solver](https://github.com/nelsonramosua/TSP) — Combinatorial Optimization in C

Exact, heuristic and metaheuristic solvers for the Traveling Salesman Problem, ATSP and vehicle routing (CVRP/VRPTW), compared side by side.

| Category | Algorithms |
|:---|:---|
| Exact | Exhaustive Search (±pruning), Held-Karp, Branch & Bound, Branch & Cut (hand-written dual simplex) |
| Heuristic | Nearest Neighbour, Greedy, Nearest/Farthest Insertion, Clarke-Wright, Christofides |
| Meta-heuristic | 2-Opt/3-Opt/Or-opt, Lin-Kernighan, Simulated Annealing, Tabu Search, GRASP, Iterated Local Search, Ant Colony, Genetic Algorithm |
| Routing | ATSP (asymmetric distances), CVRP/VRPTW (capacity + time windows, ruin & recreate) |
| Lower Bounds | MST, Held-Karp Lagrangian Relaxation |

CI/CD on Linux + macOS, Docker Hub releases, GitHub Pages docs. **Browser demo compiled to WebAssembly**, with maps of Portugal, Iberia, France, Italy and Europe.

Benchmarked on TSPLIB instances (Eil51, Oliver30, Swiss42). \
**< 3% error** vs optimal on real European city graphs with the best meta-heuristics.

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## Education

- **Licenciatura em Engenharia de Computadores e Informática (LECI)**. \
Universidade de Aveiro: Sep 2024 - Jun 2027 (Expected): Current GPA: 16/20.
- **Ensino Secundário em Ciências e Tecnologias**. \
Escola Secundária Dr. Mário Sacramento: Sep 2021 - Jun 2024: GPA: 18/20.

---

## Languages

- Portuguese - Native. 
- English - C1/C2 (Aptis ESOL Advanced, British Council, issue Apr 2024).

---

<div align="center">
<sub>Please, feel free to explore the repos, open issues, open pull requests, contribute or reach out on LinkedIn.</sub>
</div>
