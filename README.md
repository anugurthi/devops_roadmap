# DevOps Learning Roadmap 2027

**Created and maintained by [Kiran Anugurthi](https://github.com/anugurthi)**

A step-by-step guide to becoming a DevOps Engineer with curated learning resources.

**[follow](https://github.com/anugurthi) and Click ⭐ if you like the project. Pull Requests are highly appreciated.**

---

## 📋 Table of Contents

1. [Introduction](#introduction)
2. [What's New in 2027](#whats-new-in-2027)
3. [The Roadmap](#the-roadmap)
4. [Phase 1: Foundations](#phase-1-foundations) - Linux, Networking, Git, Programming
5. [Phase 2: Containers](#phase-2-containers) - Docker, Kubernetes
6. [Phase 3: Cloud & Delivery](#phase-3-cloud--delivery) - Cloud, Terraform, CI/CD
7. [Phase 4: Operate & Secure](#phase-4-operate--secure) - Observability, DevSecOps
8. [Phase 5: AI Agents](#phase-5-ai-agents) - Build, Deploy, Observe, Govern
9. [Beyond the Core](#beyond-the-core)
10. [DevOps Tools Overview](#devops-tools-overview)
11. [Recommended Books](#recommended-books)
12. [Practice & Interview Resources](#practice--interview-resources)
13. [Contributing](#contributing)
14. [License](#license)
15. [Author](#author)

---

## Introduction

DevOps combines software development (Dev) and IT operations (Ops) to shorten the development lifecycle and deliver high-quality software continuously. This roadmap provides a structured learning path with free and premium resources.

### What is DevOps?

DevOps is a culture and set of practices that brings together software development and operations teams to:
- **Automate** infrastructure and deployment processes
- **Collaborate** more effectively across teams
- **Deliver** software faster and more reliably
- **Monitor** and improve continuously

---

## What's New in 2027

| Change | What it means for you |
|---|---|
| 🆕 **AI agents are part of the job** | Learn to build, deploy, scale, observe and govern them, about 10-15 days of extra learning ([Phase 5](#phase-5-ai-agents)) |
| ⬇️ **Ansible is now optional** | Learn Terraform first |
| 🔁 **Fundamentals come first** | Linux and networking now open the roadmap |

---

## The Roadmap

![DevOps Roadmap 2027](devops_roadmap.png)

---

## Phase 1: Foundations

### 1. Linux & Scripting

**What You'll Learn:**
- Linux fundamentals and CLI
- Essential commands
- Shell scripting (Bash)
- File permissions and system management

**Free Resources:**
- [Linux Command Handbook](https://www.freecodecamp.org/news/the-linux-commands-handbook/)
- [Shell Scripting Tutorial](https://www.shellscript.sh/)
- [Ubuntu Getting Started Guide](https://itsfoss.com/getting-started-with-ubuntu/)
- [Bash Reference Manual](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html)
- [First Login: Linux basics in a simulated Ubuntu terminal](https://oncallready.dev/learn/first-login/)

**Essential Commands to Master:**
```bash
# Navigation & Files
ls, cd, pwd, mkdir, rm, cp, mv, touch, cat, grep, find

# Permissions & Processes
chmod, chown, ps, kill, top, htop

# System Info
df, du, free, uname

# Networking
ssh, scp, wget, curl, netstat

# Text Processing
grep, sed, awk, cut
```

✅ **Move on when you can:** write a shell script that checks a server's disk, memory and services, and run it on a schedule.

---

### 2. Networking & Security

**What You'll Learn:**
- OSI model and TCP/IP
- DNS and how the internet works
- Firewalls and security basics
- HTTPS and SSL/TLS
- Network troubleshooting

**Free Resources:**
- [OSI Model Explained - Cloudflare](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)
- [How DNS Works](https://howdns.works/) - Visual guide
- [How HTTPS Works](https://howhttps.works/) - Visual guide
- [Professor Messer's Network+ Course](https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-training-course/)

**Key Concepts:**
- IP addresses and subnets
- Ports and protocols (HTTP, HTTPS, SSH, FTP)
- Load balancers
- Reverse proxies
- VPNs and security groups

#### Web Servers & Load Balancing

**Free Resources:**
- [The NGINX Handbook](https://www.freecodecamp.org/news/the-nginx-handbook/)
- [What is a Reverse Proxy? - Cloudflare](https://www.cloudflare.com/learning/cdn/glossary/reverse-proxy/)
- [What is Load Balancing? - Cloudflare](https://www.cloudflare.com/learning/performance/what-is-load-balancing/)
- [Apache Server Guide](https://httpd.apache.org/docs/)

**Key Skills:**
- Configure web servers
- Set up SSL/TLS certificates
- Implement caching
- Configure firewalls
- Monitor server performance

✅ **Move on when you can:** explain what happens between typing a URL and seeing the page, and serve a site over HTTPS behind Nginx.

---

### 3. Git Version Control

**What You'll Learn:**
- Git fundamentals (clone, commit, push, pull)
- Branching and merging strategies
- Collaboration with pull requests
- GitHub/GitLab workflows

**Free Resources:**
- [Pro Git Book](https://git-scm.com/book/en/v2) - Comprehensive guide
- [Learn Git Branching](https://learngitbranching.js.org/) - Interactive tutorial
- [Atlassian Git Tutorials](https://www.atlassian.com/git) - Practical guides
- [Git Command Explorer](https://gitexplorer.com/) - Find the right commands

**Video Tutorials:**
- [Git & GitHub Tutorial - freeCodeCamp](https://www.youtube.com/watch?v=S7XpTAnSDL4)
- [Advanced Git Tutorial](https://www.youtube.com/watch?v=qsTthZi23VE)

**Key Concepts:**
- Repositories and commits
- Branches and merges
- Remote repositories
- Conflict resolution
- Pull requests and code reviews

✅ **Move on when you can:** work on a branch, open a pull request and resolve a merge conflict.

---

### 4. Programming Language

**What You'll Learn:**
- Basic programming syntax
- Data structures and algorithms
- Automation scripting
- API interaction

**Choose One Primary Language:**

#### 🐍 Python (Recommended for Beginners)
- **Why Python?** Easy to learn, great for automation, widely used in DevOps
- [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/) - Free book
- [Python Crash Course](https://ehmatthes.github.io/pcc/) - Free resource

#### 🐹 Go (Golang)
- **Why Go?** Fast, efficient, used by many DevOps tools (Docker, Kubernetes)
- [Go by Example](https://gobyexample.com/) - Hands-on introduction
- [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests) - TDD approach

#### 📜 JavaScript
- **Why JavaScript?** Useful for web automation and Node.js tools
- [The Modern JavaScript Tutorial](https://javascript.info/) - Comprehensive guide
- [Eloquent JavaScript](https://eloquentjavascript.net/) - Free book

✅ **Move on when you can:** write a script that calls an API, handles errors and saves the result.

---

## Phase 2: Containers

### 5. Containers

**What You'll Learn:**
- Container fundamentals
- Docker basics (images, containers, volumes)
- Dockerfile creation
- Docker networking
- Docker Compose for multi-container apps

**Free Resources:**
- [Docker Tutorial for Beginners - TechWorld with Nana](https://www.youtube.com/watch?v=3c-iBn73dDE)
- [Docker Crash Course](https://www.youtube.com/watch?v=pg19Z8LL06w)
- [Docker Compose Tutorial - TechWorld with Nana](https://www.youtube.com/watch?v=SXwC9fSwct8)
- [What are Containers? - Google Cloud](https://cloud.google.com/learn/what-are-containers)
- [Optimize Your Dockerfile for 5x Faster Builds - Depot](https://depot.dev/blog/optimize-your-dockerfile-for-5x-faster-builds)

**Premium Course:**
- [Docker Mastery - Udemy](https://www.udemy.com/course/docker-mastery/)

**Key Concepts:**
- Container vs VM
- Images and registries
- Volumes and networking
- Docker Compose YAML
- Container security basics

✅ **Move on when you can:** containerize an app with a small, non-root image and run it with Docker Compose.

---

### 6. Container Orchestration
- [KubeStellar Console](https://console.kubestellar.io) - AI-powered dashboard for multi-cluster Kubernetes management

**What You'll Learn:**
- Kubernetes architecture
- Pods, Deployments, Services
- kubectl commands
- Helm package manager
- K8s networking and storage

**Free Resources:**
- [Kubernetes Tutorial for Beginners - TechWorld with Nana](https://www.youtube.com/watch?v=s_o8dwzRlu4)
- [Kubernetes Learning Path - Microsoft](https://azure.microsoft.com/resources/kubernetes-learning-path/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [KodeKloud - Kubernetes for Beginners](https://kodekloud.com/learning-path-kubernetes/)

**Certification Course:**
- [Certified Kubernetes Administrator (CKA) - Udemy](https://www.udemy.com/course/certified-kubernetes-administrator-with-practice-tests/)

**Essential Components:**
- **Pods**: Smallest deployable units
- **Deployments**: Manage pod replicas
- **Services**: Expose applications
- **Ingress**: External access and routing
- **ConfigMaps/Secrets**: Configuration management
- **Persistent Volumes**: Storage management

✅ **Move on when you can:** deploy that app to Kubernetes, expose it, and debug a failing pod.

---

## Phase 3: Cloud & Delivery

### 7. Cloud Providers

**What You'll Learn:**
- Cloud fundamentals
- Compute, storage, networking services
- Identity and access management
- Governance (accounts, policies, guardrails)
- Cost optimization
- Cloud architecture patterns

**Choose One to Start:**

#### ☁️ Amazon Web Services (AWS)
- [AWS Certified Cloud Practitioner Course](https://www.youtube.com/watch?v=SOTamWNgDKc)
- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

#### 🔷 Microsoft Azure
- [Azure Fundamentals (AZ-900)](https://learn.microsoft.com/en-us/certifications/exams/az-900)
- [Azure Fundamentals Course - freeCodeCamp](https://www.youtube.com/watch?v=NKEFWyqJ5XA)

#### 🌐 Google Cloud Platform (GCP)
- [Google Cloud Associate Engineer Course](https://www.youtube.com/watch?v=jpno8FSqpc8)
- [Google Cloud Free Tier](https://cloud.google.com/free)

**Core Services to Learn:**
- **Compute**: Virtual machines, containers, serverless
- **Storage**: Object storage, databases, file systems
- **Networking**: VPCs, load balancers, CDN
- **Security**: IAM, encryption, compliance
- **Governance**: Organizations, policies, tagging, audit logs
- **Monitoring**: CloudWatch, Azure Monitor, Cloud Monitoring
- **FinOps**: Cloud cost management and optimization

✅ **Move on when you can:** run an app in a private network with least-privilege IAM and a budget alert.

---

### 8. Infrastructure as Code

**What You'll Learn:**
- Infrastructure provisioning
- IaC best practices
- State management
- Module creation

**Core Tool:**

#### 🏗️ Terraform (Most Popular)
- [Official Terraform Tutorials](https://developer.hashicorp.com/terraform/tutorials)
- [Terraform Course - freeCodeCamp](https://www.youtube.com/watch?v=SLB_c_ayRMo)
- [HashiCorp Certified Terraform Associate](https://www.youtube.com/watch?v=SPcwo0Gq9T8)

> **Ansible is optional in 2027.** Terraform now covers much of the infrastructure work it used to do. See [Optional Skills](#optional-skills).

**Key Concepts:**
- Declarative vs imperative
- State management
- Modules and reusability
- Version control for infrastructure
- Testing IaC

✅ **Move on when you can:** create and destroy that whole environment with Terraform, using remote state.

---

### 9. CI/CD & GitOps

**What You'll Learn:**
- CI/CD principles
- Pipeline creation
- Automated testing
- Deployment strategies
- Secrets management

**Popular CI/CD Tools:**

#### 🔄 GitHub Actions
- [GitHub Actions Tutorial - TechWorld with Nana](https://www.youtube.com/watch?v=R8_veQiYBjI)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Learn GitHub Actions - Microsoft](https://learn.microsoft.com/en-us/users/githubtraining/collections/n5p4a5z7keznp5)

#### 🦊 GitLab CI/CD
- [GitLab CI/CD Tutorial - TechWorld with Nana](https://www.youtube.com/watch?v=qP8kir2GUgo)
- [Get Started with GitLab CI/CD](https://docs.gitlab.com/ee/ci/quick_start/)
- [GitLab CI/CD Tutorials](https://docs.gitlab.com/ee/tutorials/)

#### 🔷 Azure Pipelines
- [Deployment jobs in YAML - Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/deployment-jobs?view=azure-devops)
- [Read deployment history in PowerShell 7 - offline exercise](https://github.com/binair-io/worre-packages/blob/main/stage-history.md). Run 104 deployed the API but failed on the website. Find the last successful run for each job and explain what you still need to check before saying which version is live.

#### 🔨 Jenkins
- [Jenkins - Zero to Hero - Udemy](https://www.udemy.com/course/jenkins-from-zero-to-hero)

**Pipeline Stages:**
1. **Source**: Code checkout from Git
2. **Build**: Compile and package
3. **Test**: Unit, integration, security tests
4. **Deploy**: Deploy to environments
5. **Monitor**: Track deployment health

#### GitOps (Modern CD)
**What is GitOps?**
Using Git as the single source of truth for declarative infrastructure and applications.
- **Tools**: ArgoCD, Flux
- **Concept**: Changes in Git trigger automatic updates in the cluster.

✅ **Move on when you can:** ship a commit to Kubernetes automatically, with tests, and roll it back.

---

## Phase 4: Operate & Secure

### 10. Monitoring & Observability

**What You'll Learn:**
- Metrics collection
- Log aggregation
- Distributed tracing
- Alerting and dashboards
- Observability principles

**Popular Tools:**

#### 📊 Prometheus & Grafana
- [Learn Prometheus](https://prometheus.io/docs/tutorials/getting_started/)
- [Learn Grafana](https://grafana.com/tutorials/)
- [Beautiful Dashboards with Grafana](https://www.youtube.com/watch?v=fzny5uUaAeY)

#### 🔍 ELK Stack (Elasticsearch, Logstash, Kibana)
- [Elastic Stack Documentation](https://www.elastic.co/guide/index.html)

#### ☁️ Cloud-Native Monitoring
- [AWS CloudWatch Tutorial](https://www.youtube.com/watch?v=qVYnlxdEebE)
- [Datadog 101 Course](https://www.youtube.com/watch?v=Js06FTU3nXo)

**The Three Pillars of Observability:**
1. **Metrics**: Time-series data (CPU, memory, requests/sec)
2. **Logs**: Event records and application logs
3. **Traces**: Request flow through distributed systems

✅ **Move on when you can:** build a dashboard and an alert that tell you the app is broken before a user does.

---

### 11. DevSecOps

**What You'll Learn:**
- Security in CI/CD pipelines
- Static/Dynamic application security testing
- Container security scanning
- Secrets management
- Compliance and policies

**Free Resources:**
- [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/)
- [SLSA Framework](https://slsa.dev/) - Supply chain security
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs)
- [Trivy Documentation](https://trivy.dev/) - Container scanning
- [Falco Runtime Security](https://falco.org/docs/)

**Security Tools:**
- **SAST**: SonarQube, Snyk
- **DAST**: OWASP ZAP, Burp Suite
- **Container Scanning**: Trivy, Clair
- **Secrets Management**: HashiCorp Vault, AWS Secrets Manager
- **Policy as Code**: Open Policy Agent (OPA)

✅ **Move on when you can:** fail a pipeline on a leaked secret or a vulnerable image.

---

## Phase 5: AI Agents

### 12. Running AI Agents

> **New for 2027.** Developers still ship software the usual way, and they now ship AI agents too. DevOps engineers are expected to run them. This is not a new job title: it is an addition to your role. Do it after steps 1–11, because agents run on the same containers, cloud, pipelines and monitoring.

**Start here:**
- [AI Agent Zero to Hero - free playlist](https://www.youtube.com/playlist?list=PLFVIGsn9TljA)
- [Code for the course](https://github.com/iam-veeramalla/ai-agents-zero-to-hero)

#### 🧱 Build
Understand what you are operating: a model, instructions, tools and memory running in a loop.
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro) - Standard way to connect agents to tools and data
- [Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) - How models call your code
- Pick one framework: [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview), [CrewAI](https://docs.crewai.com/), [Strands Agents](https://strandsagents.com/) or [Agent Development Kit](https://adk.dev/)

#### 🚀 Deploy & Scale
Package agents, ship them through CI/CD, and handle long-running requests, state, rate limits and model cost.
- Use the platform on the cloud you picked in step 7: [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html), [Microsoft Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/overview) or [Gemini Enterprise Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/overview)
- On Kubernetes: [kagent](https://kagent.dev/)

#### 🔭 Observe
Trace every model and tool call. Track latency, errors, token cost and answer quality.
- [OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai)
- [Langfuse](https://langfuse.com/docs) - Tracing and evaluation
- [Promptfoo](https://www.promptfoo.dev/docs/intro/) - Run evaluations in your pipeline

#### 🛡️ Govern
Control what each agent can access and do, keep an audit trail, and require human approval for risky actions.
- [OWASP GenAI Security Project](https://genai.owasp.org/) - Risks such as prompt injection
- [LiteLLM](https://docs.litellm.ai/) - Model gateway with budgets and rate limits
- Apply what you know: least-privilege IAM, secrets management and policy as code

✅ **Move on when you can:** deploy an agent that has limited permissions, traces you can read, a cost limit and an approval step.

---

## Beyond the Core

### Platform Engineering

**What You'll Learn:**
- Internal Developer Platforms (IDP)
- Self-service infrastructure
- Reducing cognitive load for developers

**Popular Tools:**
- **Backstage**: Open platform for building developer portals
- **Port**: Internal developer portal
- **Humanitec**: Platform orchestrator

---

### Ways of Working

**What You'll Learn:**
- Agile methodology
- Scrum framework
- SDLC phases
- Testing strategies
- Collaboration tools

**Free Resources:**
- [What is Scrum? - Atlassian](https://www.atlassian.com/agile/scrum)
- [Agile in Jira - Atlassian University](https://university.atlassian.com/student/page/1117976-the-beginner-s-guide-to-agile-in-jira-course-description)
- [SDLC Overview](https://www.tutorialspoint.com/sdlc/sdlc_overview.htm)
- [Learn SAFe](https://www.scaledagileframework.com/)

**Key Concepts:**
- **Sprints**: Time-boxed iterations (1-4 weeks)
- **User Stories**: Feature requirements from user perspective
- **Stand-ups**: Daily sync meetings
- **Retrospectives**: Continuous improvement meetings
- **Testing Automation**: Unit, integration, E2E tests

**Popular Tools:**
- Jira, Azure Boards, Trello
- Confluence, Notion for documentation
- Slack, Microsoft Teams for communication

---

### Optional Skills

Learn these when a job or project needs them.

#### 📋 Ansible and configuration management
Useful for teams that manage fleets of virtual machines.
- [Getting Started with Ansible](https://docs.ansible.com/ansible/latest/getting_started/)
- [Ansible for Beginners - KodeKloud](https://www.youtube.com/watch?v=9Ua2b06oAr4)
- [Red Hat Ansible Learning](https://www.ansible.com/resources/get-started)
- **Puppet**: [Puppet Docs](https://puppet.com/docs/puppet/latest/puppet_overview.html)
- **Chef**: [Learn Chef](https://learn.chef.io/)

#### 🤖 AI-assisted DevOps
Use AI to do your own work faster.
- **Coding assistants**: Claude Code, GitHub Copilot, Cursor
- **AIOps**: Dynatrace Davis, Datadog Watchdog
- [AI Assisted DevOps playlist](https://www.youtube.com/playlist?list=PLdpzxOOAlwvJ_qWyuqhbHteY84O1qr72a)

#### 🧠 Model serving and MLOps
For teams that host their own models.
- **Serving**: Ollama, vLLM, Hugging Face
- [MLOps playlist](https://www.youtube.com/playlist?list=PLdpzxOOAlwvJe__hVS-kN9ltxmny8gIo1)

---

## DevOps Tools Overview

![DevOps Tools Overview](devops_tools.png)

### By Category:

#### 🔄 Version Control
- Git, GitHub, GitLab, Bitbucket, Azure DevOps

#### 🔨 CI/CD
- Jenkins, GitHub Actions, GitLab CI, CircleCI, Azure Pipelines, Travis CI

#### 📦 Containers & Orchestration
- Docker, Kubernetes, OpenShift, Docker Compose, Helm

#### 🏗️ Infrastructure as Code
- Terraform, Ansible, Puppet, Chef, CloudFormation, Pulumi

#### 📊 Monitoring & Logging
- Prometheus, Grafana, ELK Stack, Datadog, Splunk, New Relic

#### ☁️ Cloud Platforms
- AWS, Azure, Google Cloud, DigitalOcean, Linode

#### 🔒 Security
- HashiCorp Vault, Trivy, SonarQube, Snyk, Falco

#### 🤖 AI Agents
- LangGraph, CrewAI, Strands Agents, ADK, MCP, Langfuse, LiteLLM, kagent

#### 📋 Project Management
- Jira, Azure Boards, Trello, Asana, Monday.com

---

## Recommended Books

### Essential Reading:

1. **[The DevOps Handbook](https://www.amazon.com/dp/1942788002)**
   - Authors: Gene Kim, Patrick Debois, John Willis, Jez Humble
   - Perfect for understanding DevOps principles and practices

2. **[The Phoenix Project](https://www.amazon.com/dp/0988262592)**
   - Authors: Gene Kim, Kevin Behr, George Spafford
   - A novel about IT, DevOps, and helping your business win

3. **[Accelerate](https://www.amazon.com/dp/1942788339)**
   - Authors: Nicole Forsgren, Jez Humble, Gene Kim
   - Science-backed insights on software delivery performance

4. **[Site Reliability Engineering](https://sre.google/books/)**
   - Authors: Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy
   - How Google runs production systems (FREE online)

5. **[Continuous Delivery](https://continuousdelivery.com/)**
   - Authors: Jez Humble, David Farley
   - Reliable software releases through automation

6. **[Team Topologies](https://www.amazon.com/dp/1942788819)**
   - Authors: Matthew Skelton, Manuel Pais
   - Organizing teams for fast flow

7. **[Fundamentals of DevOps and Software Delivery](https://www.amazon.com/dp/1098174593)**
   - Author: Yevgeniy Brikman
   - Comprehensive hands-on guide with practical examples

---

## Practice & Interview Resources

- [Getting Started](resources/getting-started.md)
- [Project Ideas](resources/project-ideas.md)
- [Interview Prep](resources/interview-prep.md)
- [Certifications](resources/certifications.md)
- [Cheat Sheets](resources/cheat-sheets/README.md)

---

## Contributing

Contributions are welcome! If you have suggestions for:
- Additional resources
- Better explanations
- New tools or practices
- Corrections or updates

Please open an issue or submit a pull request.

---

## License

This project is licensed under the Apache 2.0 License - see the [LICENSE](LICENSE) file for details.

---

## Author

**Kiran Anugurthi** - creator and maintainer of this roadmap. [Follow me on GitHub](https://github.com/anugurthi).

---

**⭐ If you find this roadmap helpful, please give it a star!**

**📧 Questions or suggestions? Open an issue!**

---

*Last Updated: December 2026*
