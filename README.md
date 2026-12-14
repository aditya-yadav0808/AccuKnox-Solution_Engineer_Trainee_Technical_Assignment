<div align="center">

# 🛡️ DVWA on Kubernetes
### Web Application Security Testing Lab

*Deploy a deliberately vulnerable web app on a KIND cluster, exploit it safely, and learn how to fix it.*

**AccuKnox Solution Engineer Trainee – Technical Assignment**

<br>

![Kubernetes](https://img.shields.io/badge/Kubernetes-KIND-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Runtime-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL%2FMariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![PHP](https://img.shields.io/badge/DVWA-PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)

![Security Level](https://img.shields.io/badge/DVWA%20Security-Low-red?style=flat-square)
![Purpose](https://img.shields.io/badge/Purpose-Educational-brightgreen?style=flat-square)

</div>

---

> [!WARNING]
> **Learning and authorized security testing only.** DVWA is intentionally vulnerable. Never expose it to the public internet, and never test these techniques on systems you do not own or have explicit written permission to assess.

---

## 📑 Table of Contents

- [✨ Project Highlights](#-project-highlights)
- [🏗️ Architecture](#️-architecture)
- [🧰 Tech Stack](#-tech-stack)
- [📁 Repository Structure](#-repository-structure)
- [🚀 Deployment Guide](#-deployment-guide)
- [🔌 Accessing the Application](#-accessing-the-application)
- [🐞 Vulnerability Demonstrations](#-vulnerability-demonstrations)
- [🧪 Useful Commands](#-useful-commands)
- [🔒 Security Notes & Cleanup](#-security-notes--cleanup)
- [✅ Project Status](#-project-status)
- [👤 Author](#-author)
- [⚖️ Disclaimer](#️-disclaimer)

---

## ✨ Project Highlights

| | |
|---|---|
| ☁️ **Cloud lab host** | AWS EC2 running Amazon Linux 2023 |
| ☸️ **Kubernetes-native** | DVWA and its database on a KIND cluster using Deployments, Services and a PersistentVolumeClaim |
| 📄 **Manifests included** | Ready-to-apply YAML files in the [`DVWA/`](DVWA/) folder |
| 🔐 **Private by design** | No public exposure. Access only via `kubectl port-forward` + SSH tunnel |
| 🐞 **3 vulnerabilities documented** | SQL Injection, Command Injection, Reflected XSS, each with evidence and fixes |
| 📸 **Screenshot evidence** | Every demonstration is backed by captured output |

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A["💻 Windows Workstation<br/>Browser: http://localhost:8080"] -->|"SSH local port-forward<br/>8080 → 8080"| B
    B["☁️ AWS EC2<br/>Amazon Linux 2023"] -->|"kubectl port-forward<br/>127.0.0.1:8080"| C

    subgraph C["☸️ KIND Cluster: dvw-cluster"]
        direction TB
        subgraph NS["Namespace: dvwa"]
            direction TB
            D["DVWA Deployment"] --> DS["DVWA Service<br/>(ClusterIP)"]
            E["MySQL/MariaDB Deployment"] --> ES["Database Service"]
            E --> PVC[("PersistentVolumeClaim<br/>2Gi")]
            D --> ES
        end
    end
```

<details>
<summary><b>Plain-text version</b></summary>

```text
Windows workstation  ──(SSH tunnel :8080)──►  AWS EC2 (Amazon Linux 2023)
                                                   │
                                          kubectl port-forward
                                                   ▼
                                  KIND cluster: dvw-cluster
                                    └── Namespace: dvwa
                                          ├── DVWA Deployment ── DVWA Service (ClusterIP)
                                          └── Database Deployment ── Database Service ── PVC (2Gi)
```
</details>

---

## 🧰 Tech Stack

| Layer | Technology |
|:--|:--|
| 🖥️ Lab host | AWS EC2, Amazon Linux 2023 |
| 🐳 Container runtime | Docker |
| ☸️ Kubernetes | KIND (cluster `dvw-cluster`), kubectl |
| 🌐 Application | DVWA (PHP / Apache) |
| 🗄️ Database | MySQL/MariaDB with a PersistentVolumeClaim |
| 🔗 Access | `kubectl port-forward` + SSH local tunnel |

---

## 📁 Repository Structure

```text
AccuKnox-Solution_Engineer_Trainee_Technical_Assignment/
├── README.md
├── Creat-kind-Cluster.yaml        # KIND cluster configuration
├── install-kindCluster            # Script to install tooling / create the cluster
├── DVWA/
│   ├── dvwa-deployment.yaml       # DVWA Deployment
│   ├── dvwa-service.yaml          # DVWA Service
│   ├── mysql-deployment.yaml      # Database Deployment
│   ├── mysql-service.yaml         # Database Service
│   └── mysql-pvc.yaml             # Database PersistentVolumeClaim
└── screenshots/
    ├── dvwa-login.png
    ├── dvwa-dashboard-security-low.png
    ├── sqli-normal-query.png
    ├── sqli-all-users-dumped.png
    ├── command-injection-ping-output.png
    ├── command-injection-additional-output.png
    ├── reflected-xss-payload.png
    └── reflected-xss-alert.png
```

---

## 🚀 Deployment Guide

```mermaid
flowchart LR
    A["1️⃣ EC2<br/>instance"] --> B["2️⃣ Install Docker,<br/>kubectl, KIND"] --> C["3️⃣ Create<br/>KIND cluster"] --> D["4️⃣ Namespace<br/>dvwa"] --> E["5️⃣ Database<br/>PVC + Deployment + Service"] --> F["6️⃣ DVWA<br/>Deployment + Service"] --> G["7️⃣ Port-forward<br/>+ SSH tunnel"]
```

### Prerequisites

- An AWS account and an EC2 instance (Amazon Linux 2023)
- Security group allowing **SSH (22) from your IP only**, with no other inbound rules
- An SSH key pair (`.pem`) and an SSH client on your workstation

### Step 1: Clone the repository on EC2

```bash
git clone https://github.com/aditya-yadav0808/AccuKnox-Solution_Engineer_Trainee_Technical_Assignment.git
cd AccuKnox-Solution_Engineer_Trainee_Technical_Assignment
```

### Step 2: Install Docker, kubectl and KIND

Use the helper script in this repo:

```bash
chmod +x install-kindCluster
./install-kindCluster
```

<details>
<summary><b>Or install manually</b></summary>

```bash
# Docker
sudo dnf install -y docker
sudo systemctl enable --now docker
sudo usermod -aG docker ec2-user        # log out and back in afterwards

# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -m 0755 kubectl /usr/local/bin/kubectl

# KIND
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
sudo install -m 0755 kind /usr/local/bin/kind
```
</details>

### Step 3: Create the KIND cluster and namespace

```bash
kind create cluster --name dvw-cluster --config Creat-kind-Cluster.yaml
kubectl create namespace dvwa
```

### Step 4: Deploy the database

```bash
kubectl apply -f DVWA/mysql-pvc.yaml -n dvwa
kubectl apply -f DVWA/mysql-deployment.yaml -n dvwa
kubectl apply -f DVWA/mysql-service.yaml -n dvwa
```

### Step 5: Deploy DVWA

```bash
kubectl apply -f DVWA/dvwa-deployment.yaml -n dvwa
kubectl apply -f DVWA/dvwa-service.yaml -n dvwa
```

### Step 6: Verify

```bash
kubectl get all -n dvwa
kubectl get pvc -n dvwa
```

All pods should show `Running` and the PVC should show `Bound`.

> [!TIP]
> Apply everything at once with `kubectl apply -f DVWA/ -n dvwa`. The database objects should be ready before DVWA starts, so if DVWA restarts a few times at first, give it a minute.

---

## 🔌 Accessing the Application

**Terminal 1 (on EC2):** forward the Service to the loopback interface and keep it running.

```bash
kubectl port-forward --address 127.0.0.1 svc/dvwa-service 8080:80 -n dvwa
```

**Terminal 2 (on your workstation):** open the SSH tunnel.

```bash
ssh -i ".\YOUR-KEY.pem" -L 8080:127.0.0.1:8080 ec2-user@YOUR-EC2-PUBLIC-DNS
```

Browse to **http://localhost:8080**, run **Setup / Reset DB** on first use, then log in with the DVWA default test credentials.

<table>
  <tr>
    <td align="center" width="50%"><b>🔑 Login page</b><br><br><img src="screenshots/dvwa-login.png" alt="DVWA login page" width="100%"></td>
    <td align="center" width="50%"><b>🏠 Dashboard (security level: Low)</b><br><br><img src="screenshots/dvwa-dashboard-security-low.png" alt="DVWA dashboard showing security level low" width="100%"></td>
  </tr>
</table>

---

## 🐞 Vulnerability Demonstrations

All demonstrations use **DVWA security level: Low** inside the isolated lab.

| # | Vulnerability | What it shows | OWASP Top 10 (2021) |
|:-:|:--|:--|:--|
| 1 | 💉 **SQL Injection** | User input altering a database query | A03: Injection |
| 2 | ⌨️ **Command Injection** | User input reaching an OS shell | A03: Injection |
| 3 | 📜 **Reflected XSS** | Untrusted input executed by the browser | A03: Injection |

---

### 1️⃣ 💉 SQL Injection

**The issue:** the *User ID* field is placed directly into a SQL query, so crafted input changes the query's logic.

| Input | Result |
|:--|:--|
| `1` | Returns one user (admin) |
| `' OR '1'='1` | `WHERE` clause is always true, so **all users** are returned |

<table>
  <tr>
    <td align="center" width="50%"><b>✅ Normal query (<code>1</code>)</b><br><br><img src="screenshots/sqli-normal-query.png" alt="SQL injection normal query returning admin" width="100%"></td>
    <td align="center" width="50%"><b>⚠️ Injected query (<code>' OR '1'='1</code>)</b><br><br><img src="screenshots/sqli-all-users-dumped.png" alt="SQL injection returning all users" width="100%"></td>
  </tr>
</table>

**💥 Impact:** unauthorized data disclosure; in real apps, possible data tampering or authentication bypass.

**🛠️ Fix:**
- Use **parameterized queries / prepared statements**, never string concatenation
- Validate input type (e.g. integer IDs only)
- Give the app a **least-privilege** database account
- Never show raw database errors to users

---

### 2️⃣ ⌨️ Command Injection

**The issue:** the *Ping a device* feature passes input to a shell command. A shell separator lets extra commands run on the server.

| Input | Result |
|:--|:--|
| `127.0.0.1` | Normal `ping` output |
| `127.0.0.1; whoami` | Ping output **plus** the server user: `www-data` |

<table>
  <tr>
    <td align="center" width="50%"><b>✅ Normal ping output</b><br><br><img src="screenshots/command-injection-ping-output.png" alt="Command injection normal ping output" width="100%"></td>
    <td align="center" width="50%"><b>⚠️ Injected command output</b><br><br><img src="screenshots/command-injection-additional-output.png" alt="Command injection showing www-data" width="100%"></td>
  </tr>
</table>

**💥 Impact:** remote command execution as the web server user, which can lead to full system compromise.

**🛠️ Fix:**
- Avoid shelling out with user input; use language-native APIs
- **Strictly validate** input (accept only a valid IP address format)
- If unavoidable, use argument arrays and escape arguments (e.g. `escapeshellarg()` in PHP)
- Run containers as **non-root**, with a read-only root filesystem and dropped capabilities

---

### 3️⃣ 📜 Reflected Cross-Site Scripting (XSS)

**The issue:** the `name` parameter is echoed into the page without encoding, so the browser runs it as script.

| Input | Result |
|:--|:--|
| `<script>alert('XSS Demonstration')</script>` | JavaScript alert fires in the browser |

<table>
  <tr>
    <td align="center" width="50%"><b>📝 Payload submitted</b><br><br><img src="screenshots/reflected-xss-payload.png" alt="Reflected XSS payload in the name field" width="100%"></td>
    <td align="center" width="50%"><b>⚠️ Script executed</b><br><br><img src="screenshots/reflected-xss-alert.png" alt="Reflected XSS alert popup" width="100%"></td>
  </tr>
</table>

**💥 Impact:** a crafted link can run script in a victim's browser, enabling session theft, phishing overlays or actions performed as the victim.

**🛠️ Fix:**
- **Output-encode** user data for its context (e.g. `htmlspecialchars()` in PHP)
- Deploy a restrictive **Content-Security-Policy**
- Set session cookies `HttpOnly`, `Secure` and `SameSite`
- Use frameworks that auto-escape output

---

## 🧪 Useful Commands

<details>
<summary><b>Cluster and namespace checks</b></summary>

```bash
kind get clusters
kubectl get nodes

kubectl get all -n dvwa
kubectl get pvc -n dvwa
```
</details>

<details>
<summary><b>Logs and troubleshooting</b></summary>

```bash
kubectl get pods -n dvwa
kubectl logs deployment/dvwa-deployment -n dvwa
kubectl describe pod <pod-name> -n dvwa
```
</details>

<details>
<summary><b>Restart a deployment</b></summary>

```bash
kubectl rollout restart deployment/dvwa-deployment -n dvwa
```
</details>

---

## 🔒 Security Notes & Cleanup

- 🚫 Keep DVWA isolated. **Do not** expose it to the internet, and restrict the EC2 security group to SSH from your IP only.
- 🔑 Use test credentials only. Never commit real passwords, private keys, tokens or `.env` files.
- ☁️ Never commit cloud access keys, kubeconfig files or SSH private keys.
- 📝 State the DVWA security level in every demonstration.
- 🧹 Remove all lab resources when finished:

```bash
kubectl delete namespace dvwa
kind delete cluster --name dvw-cluster
# then terminate the EC2 instance and delete unused volumes and security groups in AWS
```

---

## ✅ Project Status

- [x] KIND/Kubernetes-based DVWA lab set up
- [x] Kubernetes manifests added (`DVWA/` folder, cluster config and install script)
- [x] SQL Injection evidence added
- [x] Command Injection evidence added
- [x] Reflected XSS evidence added
- [x] Deployment guide in README
- [ ] Add a short conclusion and lessons learned

---

## 👤 Author

**Aditya Yadav**

[![GitHub](https://img.shields.io/badge/GitHub-aditya--yadav0808-181717?style=flat-square&logo=github)](https://github.com/aditya-yadav0808)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aditya%20Yadav-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/aditya-yadav-17b262290)

---

## ⚖️ Disclaimer

This repository is for educational use in a controlled lab environment. The author is not responsible for misuse. Only perform security testing on systems for which you have explicit authorization.

<div align="center">

⭐ If this project helped you learn, consider giving it a star.

</div>
