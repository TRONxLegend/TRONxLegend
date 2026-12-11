<div align="center">

<img src="./assets/header.svg" width="100%" alt="Ayush Singh — Full Stack Developer, SDE-1 @ Hirestar.io"/>

<img src="./assets/terminal.svg" width="100%" alt="ayush terminal"/>

<img src="https://img.shields.io/badge/role-SDE--1-00F0FF?style=flat-square&labelColor=000000" />
<a href="https://hirestar.io"><img src="https://img.shields.io/badge/%40-Hirestar.io-00F0FF?style=flat-square&labelColor=000000" /></a>
<img src="https://img.shields.io/badge/stack-full-00F0FF?style=flat-square&labelColor=000000" />
<img src="https://img.shields.io/badge/build-passing-3FB950?style=flat-square&labelColor=000000" />
<img src="https://img.shields.io/badge/learning-AWS-FF9900?style=flat-square&labelColor=000000&logo=amazonaws&logoColor=FF9900" />
<img src="https://komarev.com/ghpvc/?username=tronxlegend&label=views&color=00F0FF&style=flat-square&labelColor=000000" />

</div>

<br/>

> [!TIP]
> **This README is a CLI.** Every command below is clickable. Click one to run it. ▸

```console
$ ayush --help

Usage: ayush <command> [flags]

Commands:
  man         read the manual page
  work        show current deployment
  stack       list installed packages
  ship        print the system architecture
  hire        apply the Developer manifest
  stats       fetch telemetry from GitHub
  contact     open a connection
```

<details>
<summary><code>$ man ayush</code></summary>

<br/>

```man
AYUSH(1)                       User Commands                       AYUSH(1)

NAME
       ayush - full stack developer, SDE-1 @ Hirestar.io

SYNOPSIS
       ayush [--frontend] [--backend] [--devops] [--cloud] <idea>

DESCRIPTION
       Takes an <idea> and returns a production-ready product.
       Designs interfaces in Figma, builds them in React, wires them
       to Node.js APIs and databases, then containerizes, tests and
       deploys the whole thing through a CI/CD pipeline.

       Works best in collaborative environments. Turns "works on my
       machine" into "works everywhere".

OPTIONS
       --frontend     React, JavaScript, HTML5, CSS3, Figma
       --backend      Node.js, PHP, C, C++
       --database     MongoDB, MySQL, Firebase
       --devops       Docker, Kubernetes, Jenkins, Linux, Git
       --cloud        AWS (learning), GCP

ENVIRONMENT
       LOCATION=India
       COFFEE=required

BUGS
       Occasionally refactors code that was already working.
       Cannot stop at "good enough".

SEE ALSO
       portfolio(1), linkedin(1), hirestar.io(8)

Ayush Singh                        2026                          AYUSH(1)
```

</details>

<details>
<summary><code>$ ayush work</code></summary>

<br/>

```console
$ kubectl get pods -n career

NAME                          READY   STATUS             RESTARTS   AGE
sde-1-hirestar-io             1/1     Running            0          current
fullstack-dev                 1/1     Running            0          always
devops-pipeline               1/1     Running            0          always
aws-learning                  0/1     ContainerCreating  0          now
bug-free-code                 0/1     CrashLoopBackOff   ∞          forever
```

</details>

<details>
<summary><code>$ ayush stack</code></summary>

<br/>

```console
$ npm ls --depth=0
ayush@sde-1 ~/hirestar.io
```

<table>
  <tr><td align="right"><code>├── frontend</code></td><td><img src="https://skillicons.dev/icons?i=react,js,html,css,figma&theme=dark" /></td></tr>
  <tr><td align="right"><code>├── backend</code></td><td><img src="https://skillicons.dev/icons?i=nodejs,php,c,cpp&theme=dark" /></td></tr>
  <tr><td align="right"><code>├── database</code></td><td><img src="https://skillicons.dev/icons?i=mongodb,mysql,firebase&theme=dark" /></td></tr>
  <tr><td align="right"><code>├── devops</code></td><td><img src="https://skillicons.dev/icons?i=docker,kubernetes,jenkins,linux,git,github&theme=dark" /></td></tr>
  <tr><td align="right"><code>├── cloud</code></td><td><img src="https://skillicons.dev/icons?i=aws,gcp&theme=dark" /></td></tr>
  <tr><td align="right"><code>└── tooling</code></td><td><img src="https://skillicons.dev/icons?i=vscode,postman&theme=dark" /></td></tr>
</table>

</details>

<details>
<summary><code>$ ayush ship</code></summary>

<br/>

```mermaid
flowchart LR
    subgraph Client
      UI[React UI]
    end
    subgraph Server
      API[Node.js API]
      PHP[PHP Services]
    end
    subgraph Data
      M[(MongoDB)]
      S[(MySQL)]
      F[(Firebase)]
    end
    subgraph Pipeline
      G[git push] --> J[Jenkins CI] --> D[Docker build] --> K[Kubernetes]
    end
    subgraph Cloud
      AWS[AWS]
      GCP[GCP]
    end

    UI -- REST --> API
    UI -- REST --> PHP
    API --> M
    API --> F
    PHP --> S
    K --> AWS
    K --> GCP

    classDef box fill:#0D1117,stroke:#00F0FF,stroke-width:1.5px,color:#E6EDF3;
    class UI,API,PHP,M,S,F,G,J,D,K,AWS,GCP box;
```

</details>

<details>
<summary><code>$ ayush hire --dry-run</code></summary>

<br/>

```yaml
# developer.yaml  →  kubectl apply -f developer.yaml
apiVersion: people/v1
kind: Developer
metadata:
  name: ayush-singh
  namespace: hirestar-io
  labels:
    role: full-stack
    level: sde-1
    handle: TRONxLegend
spec:
  replicas: 1                     # there's only one of me
  image: ayush/fullstack:latest
  resources:
    requests:
      coffee: "2 cups/day"
    limits:
      meetings: "1 hour/day"
  skills:
    frontend: [react, javascript, html, css, figma]
    backend:  [nodejs, php, c, cpp]
    data:     [mongodb, mysql, firebase]
    devops:   [docker, kubernetes, jenkins, linux, git]
    cloud:    [gcp, aws]
  readinessProbe:
    exec:
      command: ["ask", "me", "about", "development", "or", "devops"]
  restartPolicy: Always           # never gives up on a bug
```

</details>

<details>
<summary><code>$ ayush stats</code></summary>

<br/>

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=tronxlegend&show_icons=true&hide_border=true&bg_color=0D1117&title_color=00F0FF&icon_color=00F0FF&text_color=C9D1D9&ring_color=00F0FF&rank_icon=github" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs?username=tronxlegend&layout=compact&hide_border=true&bg_color=0D1117&title_color=00F0FF&text_color=C9D1D9" />

<img src="https://streak-stats.demolab.com?user=tronxlegend&hide_border=true&background=0D1117&ring=00F0FF&fire=00F0FF&currStreakLabel=00F0FF&sideLabels=00F0FF&currStreakNum=C9D1D9&sideNums=C9D1D9&dates=8B949E&stroke=00F0FF" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=tronxlegend&bg_color=0D1117&color=00F0FF&line=00F0FF&point=FFFFFF&area=true&area_color=00F0FF&hide_border=true&custom_title=commit%20telemetry" width="100%"/>

</div>

</details>

<details>
<summary><code>$ ayush contact</code></summary>

<br/>

```console
$ nc -v ayush 443
Connection to ayush port 443 [tcp/https] succeeded!
> always open to talk dev, devops & collaboration
```

<a href="https://tronxlegend.github.io/AYUSH-Portfolio/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=googlechrome&logoColor=00F0FF" /></a>
<a href="https://www.linkedin.com/in/ayush-singh-993b87253"><img src="https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge&logo=linkedin&logoColor=00F0FF" /></a>
<a href="https://twitter.com/ayushsi91546905"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=00F0FF" /></a>
<a href="https://instagram.com/aayush__183"><img src="https://img.shields.io/badge/Instagram-000000?style=for-the-badge&logo=instagram&logoColor=00F0FF" /></a>
<a href="https://discord.com/invite/Aeb9PNnW"><img src="https://img.shields.io/badge/Discord-000000?style=for-the-badge&logo=discord&logoColor=00F0FF" /></a>
<a href="mailto:ayush.singh.csbs22@ggits.net"><img src="https://img.shields.io/badge/Email-000000?style=for-the-badge&logo=gmail&logoColor=00F0FF" /></a>

</details>

<br/>

### `$ jenkins build ship-to-prod --follow`

<img src="./assets/pipeline.svg" width="100%" alt="live CI/CD pipeline"/>

<br/>

### `$ top -u ayush`

<img src="./assets/htop.svg" width="100%" alt="ayush process monitor"/>

<br/>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TRONxLegend/TRONxLegend/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/TRONxLegend/TRONxLegend/output/github-snake.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/TRONxLegend/TRONxLegend/output/github-snake-dark.svg" />
</picture>

<sub><code>[Process completed with exit code 0]</code> — thanks for reading the source 👾</sub>

</div>
