# Erfan Behzadi

<p align="center">
  Linux Infrastructure · CI/CD · Containers · Monitoring
</p>

<p align="center">
  I build reproducible infrastructure labs and automation projects around Linux systems, delivery pipelines, reverse proxies, observability, and centralized logging.
</p>

---

## Featured projects

These projects explore practical infrastructure problems through reproducible labs, implementation notes, and automated validation.

| Project | What it demonstrates | Automated checks |
|---|---|---|
| [Centralized Nginx Reverse Proxy](https://github.com/erfanbehzadi/centralized-nginx-reverse-proxy) | A 20-service gateway lab with hostname-based routing, centralized TLS, validated inventory, and generated Nginx configuration. | [![CI](https://github.com/erfanbehzadi/centralized-nginx-reverse-proxy/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/erfanbehzadi/centralized-nginx-reverse-proxy/actions/workflows/validate.yml) |
| [Zabbix + Grafana Infrastructure Monitoring](https://github.com/erfanbehzadi/zabbix-grafana-infrastructure-monitoring) | A 30-host monitoring lab with Linux baselines, official Zabbix application templates, and provisioned Grafana dashboards. | [![CI](https://github.com/erfanbehzadi/zabbix-grafana-infrastructure-monitoring/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/erfanbehzadi/zabbix-grafana-infrastructure-monitoring/actions/workflows/ci.yml) |
| [LogFlow — Centralized Logging Pipeline](https://github.com/erfanbehzadi/LogFlow) | An event pipeline using RabbitMQ, Vector, Elasticsearch, and Kibana, including validation and dead-letter routing. | [![CI](https://github.com/erfanbehzadi/LogFlow/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/erfanbehzadi/LogFlow/actions/workflows/ci.yml) |

## More infrastructure projects

| Project | Focus |
|---|---|
| [High Availability Web Infrastructure](https://github.com/erfanbehzadi/High-Availability-Web-Infrastructure-with-Docker-Nginx-Keepalived) | Active/passive failover with Docker, Nginx, Keepalived, and VRRP. |
| [Docker Observability Stack](https://github.com/erfanbehzadi/monitoring-stack-project) | Linux and container metrics with Prometheus and Grafana, plus Docker management and log inspection. |
| [Flask CI/CD + Kubernetes](https://github.com/erfanbehzadi/flask-cicd-k8s-monitoring) | GitLab CI/CD, Docker image delivery, Kubernetes manifests, tests, and monitoring configuration. |
| [Jenkins CI/CD Pipeline](https://github.com/erfanbehzadi/devops-project) | Maven build and tests, SonarQube analysis, and Nexus artifact publishing through Jenkins. |

## Technical focus

**Linux and infrastructure:** Linux administration, networking fundamentals, Nginx, Keepalived

**CI/CD and containers:** GitLab CI/CD, Jenkins, Docker, Docker Compose, Nexus, Maven

**Monitoring and logging:** Zabbix, Prometheus, Grafana, Elasticsearch, Kibana, Vector, RabbitMQ

**Platforms and databases:** Kubernetes, PostgreSQL, MongoDB, MySQL

I distinguish between tools used in hands-on labs and tools used in my day-to-day work. Each repository documents its own setup, validation scope, assumptions, and limitations.

## Notes and references

- [Nginx Handbook](https://github.com/erfanbehzadi/Nginx-Handbook) — Persian-language learning guide with an [English index](https://github.com/erfanbehzadi/Nginx-Handbook/blob/main/README.en.md), covering Nginx fundamentals and practical scenarios.
- [Linux Cheat Sheet](https://github.com/erfanbehzadi/linux-cheat-sheet) — Linux administration and troubleshooting command reference.
- [MongoDB Cheat Sheet](https://github.com/erfanbehzadi/mongodb-cheat-sheet) — MongoDB operations, queries, indexes, and aggregation.
- [HTTP Status Code Guide](https://github.com/erfanbehzadi/HTTP-Status-Code-Guide) — Categorized HTTP response status reference.

## Collaboration

Issues, reproducible bug reports, documentation improvements, and focused pull requests are welcome. Please include the environment, exact steps to reproduce, and expected versus actual behavior when reporting a problem.

- [Browse all repositories](https://github.com/erfanbehzadi?tab=repositories)
- [Contribution guidelines](https://github.com/erfanbehzadi/.github/blob/main/CONTRIBUTING.md)
- [Support guidelines](https://github.com/erfanbehzadi/.github/blob/main/SUPPORT.md)

---

<sub>These repositories are hands-on labs and technical notes. Synthetic inventories and local credentials are for demonstration only; follow each project's security notes before adapting it to another environment.</sub>
