<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Mojojo4Ever&fontSize=60&fontColor=ffffff&animation=fadeIn&desc=DevOps%20%E2%80%A2%20Cloud%20%E2%80%A2%20Security&descAlignY=65&descSize=20" alt="Mojojo4Ever" width="100%">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=36BCF7&center=true&vCenter=true&width=620&lines=DevOps+%26+Security+Engineer;AWS+%C2%B7+Terraform+%C2%B7+Kubernetes;Infrastructure+as+code%2C+secured+by+default;Building+audit+%26+anti-phishing+tools;Studying+for+CEH" alt="Typing intro">
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Mojojo4Ever&color=36BCF7&style=flat-square&label=Profile+views" alt="Profile views">
  <a href="https://github.com/Mojojo4Ever?tab=followers"><img src="https://img.shields.io/github/followers/Mojojo4Ever?style=flat-square&color=36BCF7&label=Followers" alt="Followers"></a>
</p>

---

## 🧑‍💻 About me

I build and run **cloud infrastructure as code** on AWS, Terraform and Kubernetes, and I write the **security
tools** that keep systems auditable and their users safe.

```yaml
whoami:
  role: DevOps & Security Engineer
  cloud: [AWS: EKS, RDS, S3, ECR]
  infrastructure_as_code: [Terraform]
  containers: [Docker, Kubernetes]
  observability: [Prometheus, Grafana]
  security: [DevSecOps, Burp Suite, CEH (studying)]
  currently_building: [ShellSafe, PhishHunter-IN]
```

- ☁️ AWS infrastructure with Terraform: EKS clusters, RDS with backups, S3 and ECR cross-region replication.
- ☸️ Kubernetes from the ground up: kubeadm clusters, multi-master high availability, network policies, quotas, secrets, storage and etcd backups.
- 🛡️ Security tooling: print-job auditing for Windows (**ShellSafe**) and phishing-link blocking (**PhishHunter-IN**).
- 📚 Studying ethical hacking (CEH).

## 🧰 Toolbox

<p align="center"><b>Cloud · Infrastructure as code · Containers · Observability</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,terraform,kubernetes,docker,nginx,prometheus,grafana,githubactions&theme=dark" alt="Cloud and DevOps tools">
</p>

<p align="center"><b>Systems · Scripting</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=linux,ubuntu,bash,powershell,python,git,github,windows&theme=dark" alt="Systems and scripting">
</p>

<p align="center"><b>Security</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/DevSecOps-0f2027?style=for-the-badge&logo=securityscorecard&logoColor=36BCF7" alt="DevSecOps">
  <img src="https://img.shields.io/badge/Burp%20Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white" alt="Burp Suite">
  <img src="https://img.shields.io/badge/CEH-studying-2c5364?style=for-the-badge" alt="CEH (studying)">
</p>

<p align="center"><b>Also code in</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,rust,kotlin,java,dart,flutter,nestjs,postgres,redis,sqlite&theme=dark" alt="Languages and data stores">
</p>

## 🚀 Projects

<sub>These repositories are private, so there are no links. Ask me if you'd like a walkthrough.</sub>

### ⚙️ Infrastructure and DevOps

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>☁️ AWS Terraform modules</h4>
      EKS clusters built three ways (plain resources, custom VPC networking, the community module), RDS with automated backups, and S3 and ECR cross-region replication for disaster recovery.
      <br><br>
      <img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white">
      <img src="https://img.shields.io/badge/EKS-FF9900?style=flat-square&logo=amazoneks&logoColor=white">
      <img src="https://img.shields.io/badge/RDS-527FFF?style=flat-square&logo=amazonrds&logoColor=white">
      <img src="https://img.shields.io/badge/S3-569A31?style=flat-square&logo=amazons3&logoColor=white">
    </td>
    <td width="50%" valign="top">
      <h4>☸️ Kubernetes toolkit</h4>
      Install scripts for kubeadm clusters on CentOS and Ubuntu, and a multi-master high-availability setup. Also covers network policies, resource quotas, secrets and configmaps, dynamic NFS storage, etcd snapshot backups, and deployment manifests for ASP.NET, Angular, Spring Boot and NGINX.
      <br><br>
      <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white">
      <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white">
      <img src="https://img.shields.io/badge/etcd-419EDA?style=flat-square&logo=etcd&logoColor=white">
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4>🐳 Thunai platform</h4>
      Production-style deployment of an elderly-care booking service. One-script Docker Compose deploy with the API, PostgreSQL, Redis and the mobile apps; end-to-end tests run against the live stack.
      <br><br>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
      <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white">
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
      <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white">
      <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white">
    </td>
  </tr>
</table>

### 🛡️ Security

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🖨️ ShellSafe</h4>
      Windows service that records every print job (who, which printer, how many pages, which document) to an audit database. Cross-checks the Windows event log, runs daily integrity checks and backups, and exports CSV, Excel and PDF reports. Ships as an MSI installer with code-signing support.
      <br><br>
      <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white">
      <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white">
      <img src="https://img.shields.io/badge/WiX-MSI-0078D4?style=flat-square&logo=windows&logoColor=white">
    </td>
    <td width="50%" valign="top">
      <h4>🎣 PhishHunter-IN</h4>
      Detects and blocks phishing links received through WhatsApp, SMS and other messages.
      <br><br>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
    </td>
  </tr>
</table>

### 🧩 Other tools

| Project | What it does | Built with |
|---|---|---|
| 🦀 **redditrip-rs** | Concurrent media downloader with a GUI and a command line. Stores credentials in Windows Credential Manager and sanitises HTML output. | Rust, tokio, SQLite |
| 🏫 **UAMS** | Asset register for a university: IT equipment, furniture, lab equipment and infrastructure. | Python |
| 🎧 **Akshara and Sangraha** | Hi-res lossless audio player and FLAC downloader for Android. | Kotlin |

## 🌱 Open source I learn from and build on

- 🔐 [terraform-aws-secure-baseline-2023](https://github.com/Mojojo4Ever/terraform-aws-secure-baseline-2023) and
  [terraform-aws-cis-controls](https://github.com/Mojojo4Ever/terraform-aws-cis-controls): AWS security
  baselines (CloudTrail, Config, alarms, CIS controls).
- 📈 [terraform-aws-eks-grafana-prometheus](https://github.com/Mojojo4Ever/terraform-aws-eks-grafana-prometheus)
  and [1terraform-kubernetes-kube-prometheus-stack](https://github.com/Mojojo4Ever/1terraform-kubernetes-kube-prometheus-stack):
  monitoring on EKS.
- 🏗️ [three-tier-architecture-demo](https://github.com/Mojojo4Ever/three-tier-architecture-demo): a
  microservices app with 12 services on AWS EKS.
- 🗺️ [DevOps-Roadmap](https://github.com/Mojojo4Ever/DevOps-Roadmap): the DevOps roadmap I follow, where I'm
  adding a DevSecOps and security track.
- 📥 [ripme4](https://github.com/Mojojo4Ever/ripme4/tree/reddit-comment-media): my fork of RipMe, adding Reddit
  comment-link downloading at original resolution.

## 📊 GitHub stats

<p align="center">
  <img height="170" src="https://streak-stats.demolab.com?user=Mojojo4Ever&theme=tokyonight&hide_border=true" alt="GitHub contribution streak">
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Mojojo4Ever&theme=tokyonight" alt="GitHub stats">
</p>

## 🤝 Connect

<p align="center">
  <a href="https://github.com/Mojojo4Ever"><img src="https://img.shields.io/badge/GitHub-Mojojo4Ever-181717?style=for-the-badge&logo=github" alt="GitHub"></a>
  <!-- Add more links here, for example LinkedIn or email. -->
</p>

<!-- Footer -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=110&section=footer" alt="" width="100%">
</p>
