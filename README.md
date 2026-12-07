# Hi, I'm Mojojo4Ever 👋

**DevOps and security engineer.** I build and run cloud infrastructure as code: AWS, Terraform and
Kubernetes. I also write the tools that keep systems auditable and their users safe.

- ☁️ AWS infrastructure with Terraform: EKS clusters, RDS with backups, S3 and ECR cross-region replication.
- ☸️ Kubernetes from the ground up: kubeadm clusters, multi-master high availability, network policies, quotas, secrets, storage and etcd backups.
- 🛡️ Security tooling: print-job auditing for Windows (**ShellSafe**) and phishing-link blocking (**PhishHunter-IN**).
- 📚 Studying ethical hacking (CEH).

## Toolbox

**Cloud and infrastructure as code**<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Amazon EKS](https://img.shields.io/badge/Amazon%20EKS-FF9900?style=flat&logo=amazoneks&logoColor=white)
![Amazon RDS](https://img.shields.io/badge/Amazon%20RDS-527FFF?style=flat&logo=amazonrds&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=flat&logo=amazons3&logoColor=white)

**Containers and orchestration**<br>
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat&logo=nginx&logoColor=white)
![etcd](https://img.shields.io/badge/etcd-419EDA?style=flat&logo=etcd&logoColor=white)

**Observability**<br>
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)

**Security**<br>
![Burp Suite](https://img.shields.io/badge/Burp%20Suite-FF6633?style=flat&logo=burpsuite&logoColor=white)
![CEH](https://img.shields.io/badge/CEH-studying-blue?style=flat)

**Systems and scripting**<br>
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat&logo=windows&logoColor=white)

**Also code in**<br>
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)

## Projects

These repositories are private, so there are no links. Ask me if you'd like a walkthrough.

### Infrastructure and DevOps

| Project | What it does | Built with |
|---|---|---|
| **AWS Terraform modules** | EKS clusters built three ways (plain resources, custom VPC networking, the community module), RDS with automated backups, and S3 and ECR cross-region replication for disaster recovery. | Terraform, AWS EKS, RDS, S3, ECR |
| **Kubernetes toolkit** | Install scripts for kubeadm clusters on CentOS and Ubuntu, and a multi-master high-availability setup. Also covers network policies, resource quotas, secrets and configmaps, dynamic NFS storage, etcd snapshot backups, the dashboard, and deployment manifests for ASP.NET, Angular, Spring Boot and NGINX. | Kubernetes, Bash, YAML |
| **Thunai platform** | Production-style deployment of an elderly-care booking service. One-script Docker Compose deploy with the API, PostgreSQL, Redis and the mobile apps; end-to-end tests run against the live stack. | Docker, NestJS, PostgreSQL, Redis, Flutter |

### Security

| Project | What it does | Built with |
|---|---|---|
| **ShellSafe** | Windows service that records every print job (who, which printer, how many pages, which document) to an audit database. Cross-checks the Windows event log, runs daily integrity checks and backups, and exports CSV, Excel and PDF reports. Ships as an MSI installer with code-signing support. | C#, .NET, SQLite, WiX |
| **PhishHunter-IN** | Detects and blocks phishing links received through WhatsApp, SMS and other messages. | Python |

### Other tools

| Project | What it does | Built with |
|---|---|---|
| **redditrip-rs** | Concurrent media downloader with a GUI and a command line. Stores credentials in Windows Credential Manager and sanitises HTML output. | Rust, tokio, SQLite |
| **UAMS** | Asset register for a university: IT equipment, furniture, lab equipment and infrastructure. | Python |
| **Akshara and Sangraha** | Hi-res lossless audio player and FLAC downloader for Android. | Kotlin |

## Open source I learn from and build on

- [terraform-aws-secure-baseline-2023](https://github.com/Mojojo4Ever/terraform-aws-secure-baseline-2023) and
  [terraform-aws-cis-controls](https://github.com/Mojojo4Ever/terraform-aws-cis-controls): AWS security
  baselines (CloudTrail, Config, alarms, CIS controls).
- [terraform-aws-eks-grafana-prometheus](https://github.com/Mojojo4Ever/terraform-aws-eks-grafana-prometheus)
  and [1terraform-kubernetes-kube-prometheus-stack](https://github.com/Mojojo4Ever/1terraform-kubernetes-kube-prometheus-stack):
  monitoring on EKS.
- [three-tier-architecture-demo](https://github.com/Mojojo4Ever/three-tier-architecture-demo): a
  microservices app with 12 services on AWS EKS.
- [ripme4](https://github.com/Mojojo4Ever/ripme4/tree/reddit-comment-media): my fork of RipMe, adding Reddit
  comment-link downloading at original resolution.

## GitHub stats

![GitHub stats](https://github-readme-stats.vercel.app/api?username=Mojojo4Ever&show_icons=true&hide_border=true&count_private=true)

## Contact

[![GitHub](https://img.shields.io/badge/GitHub-Mojojo4Ever-181717?style=flat&logo=github)](https://github.com/Mojojo4Ever)
<!-- Add more links here, for example LinkedIn or email. -->
