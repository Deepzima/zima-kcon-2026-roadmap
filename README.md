# 🚀 ZIMA — KubeCon EU 2026 Roadmap

> **KubeCon + CloudNativeCon Europe 2026**
> 📍 RAI Amsterdam | 🗓️ 23–26 Marzo 2026 | 🎫 KubeCon Only Pass

Roadmap personale per la KubeCon EU 2026 — sessioni, working group, e percorso di studio focalizzato su **Platform Engineering**, **AI/ML su Kubernetes**, **Emerging + Advanced**, con attenzione speciale all'ecosistema **Emissary-ingress / Envoy / Gateway API**.

---

## 📂 Contenuti

```
zima-kcon-2026-roadmap/
├── README.md                  ← questo file (roadmap + tabelle + diagramma)
├── slides/
│   ├── kubecon-prep-guide.pptx  ← prep guide co-located events (18 slide)
│   └── kubecon-planner.pptx     ← planner giorno per giorno mar-gio (8 slide)
└── .gitignore
```

---

## 🗺️ Roadmap Overview

```mermaid
graph TB
    subgraph "🟢 LUN 23 — Co-located Events (No All-Access)"
        L1[🆓 Workshop AWS<br/>Platform Eng + GenAI Inference]
        L2[⚡ Lightning Talks<br/>Envoy, KServe, Crossplane, OCM]
        L1 --> L2
    end

    subgraph "🔵 MAR 24 — Keynote + Sessions"
        T1[🎤 Keynote Block<br/>From Orbit to the Grid + Vision AI]
        T2[🔒 MLSecOps: Securing AI/ML Lifecycle<br/>Dell + Ericsson]
        T3[📡 5G Core on K8s → 6G<br/>Swisscom + Telstra]
        T4[🔑 API is the New SSH<br/>Zero-Trust VM Platform]
        T5[🤖 What LLMs Know About K8s Security<br/>Datadog]
        T6[🌐 SIG Network: AI Networking on K8s<br/>Red Hat, Google, NVIDIA, IBM]
        T7[⚙️ Enterprise Agentic Migrations<br/>Adobe]
        T8[🎉 KubeCrawl Networking Event]
        T1 --> T2 --> T4 --> T5 --> T6 --> T7 --> T8
        T1 --> T3
    end

    subgraph "🟣 MER 25 — Deep Dive Day"
        W1[🎤 Keynote: Inference to Agents]
        W2[🎮 GPUs on K8s: nvidia.com/gpu:1<br/>LearnKube]
        W3[🧩 Sandbox Operator MCP<br/>Alibaba Cloud]
        W4[📚 Tutorial: DRA GPUs for MLOps<br/>Red Hat]
        W5[🚪 AI Gateway Working Group<br/>Red Hat + Palo Alto]
        W6[🇪🇺 EU Sovereign Cloud AI Stack<br/>SAP + NVIDIA]
        W7[🛰️ PaaS nello Spazio<br/>Thales Alenia Space]
        W8[🔀 Envoy in Era of Agentic Workloads<br/>Google + Tetrate]
        W1 --> W2 --> W3 --> W4 --> W5 --> W6 --> W8
        W6 -.-> W7
    end

    subgraph "🟠 GIO 26 — Closing + Advanced"
        H1[🎤 Closing Keynotes]
        H2[🛡️ KServe Zero-Trust Inference<br/>Jozu + Nutanix]
        H3[📦 GenAI Production Patterns<br/>Red Hat + Diagrid]
        H4[🔌 Enterprise MCP Adoption<br/>Solo.io]
        H5[📦 Helm 4 Is Here<br/>Maintainer Track]
        H6[🏪 Walmart Edge: 5000 Clusters<br/>Walmart + Argo]
        H1 --> H2 --> H3 --> H4 --> H5
        H4 -.-> H6
    end

    subgraph "🔴 Emissary / Envoy / Gateway API Track"
        E1[EnvoyCon Theater Sessions<br/>ingress-nginx → Envoy Gateway]
        E2[Envoy: Past, Present, Future<br/>Tetrate, Isovalent, Google, Spotify]
        E3[Gateway API: Ingress to the Future<br/>Isovalent + Google]
        E4[Envoy Agentic Workloads<br/>Maintainer Track]
        E5[kgateway Lightning Talk]
        E6[AI Gateway WG in K8s]
        E7[MCP Routing in Linkerd]
        E8[Ingress2Gateway 1.0<br/>Ingress-NGINX retirement Mar 2026]
        E1 --> E2 --> E3 --> E4
        E4 --> E6
        E5 --> E6
        E6 -.-> E7
        E3 -.-> E8
    end

    L2 --> T1
    T8 --> W1
    W8 --> H1
    W5 --> E6
    W8 --> E4
```

---

## 🎯 Focus: Emissary-ingress & Ecosistema Envoy

[Emissary-ingress](https://github.com/emissary-ingress/emissary) è un API Gateway CNCF Incubating costruito su Envoy Proxy. Alla KubeCon 2026, il contesto è particolarmente interessante per questi motivi:

- **Ingress-NGINX va in pensione** (Marzo 2026) — `ingress2gateway` 1.0 è appena uscito, spinge la migrazione verso Gateway API
- **Gateway API è lo standard** — Emissary lo implementa, come Envoy Gateway, kgateway, Contour
- **AI Gateway Working Group** — nuovo WG in K8s per standardizzare gateway AI/MCP, basato sull'ecosistema Envoy
- **Envoy per workload agentici** — il talk di Google/Tetrate esplora come Envoy si adatta al mondo MCP/agents
- **EnvoyCon al Cloud Native Theater** — sessioni gratuite (senza All-Access) su migrazione da ingress-nginx, architettura Envoy a Spotify, e MCP tool calls via Envoy ext_proc

### Note rapide per il progetto exo/libp2p

Il lavoro su peer discovery e bootstrap statico nel PR #1690 di `exo-explore/exo` ha paralleli con i pattern di service discovery in Envoy/Emissary:
- **Static bootstrap** ↔ Envoy usa bootstrap config con static clusters per endpoint noti
- **mDNS discovery limitations** ↔ Envoy Service Discovery (EDS/ADS) risolve problemi simili in ambienti headless
- **`--bootstrap-peers` pattern** ↔ analogo al concetto di `static_resources.clusters` in Envoy config

---

## 📋 Sessioni: Tabella Completa

### Martedì 24 Marzo

| Orario (CET) | Sessione | Speaker | Sala | Track | Priorità |
|---|---|---|---|---|---|
| 09:00–10:30 | Keynote Block: From Orbit to the Grid + Vision Talks AI | Faseela K (Ericsson), Chris Holmes (Planet Labs), M. Reichenbach (1KOMMA5°) | Hall 12 | 🔵 Keynote | ⭐ |
| 11:00–11:30 | Securing the AI/ML Lifecycle With MLSecOps | Bahaulddin Shammary (Dell), Andrey Shorov (Ericsson) | Auditorium | 🟣 AI/ML | ⭐ |
| 11:00–11:30 | Why Is It So Hard to Run a 5G Core on K8s—6G | Joel Studler (Swisscom), Ashan Senevirathne (Telstra) | Hall 7 \| Room C | 🟠 Emerging | alt |
| 12:00–12:30 | API is the New SSH: Zero-Trust VM Platform on K8s | Evangelista Tragni (Devoteam) | Hall 7 \| Room C | 🔵 Platform | ⭐ |
| 14:30–15:00 | What LLMs Do, and Don't, Know About Securing K8s | Rory McCune (Datadog) | Hall 11 | 🟣 Security+AI | ⭐ |
| 14:30–15:00 | From Laptop to Cluster: AI Workloads Podman → K8s | Ashley Cui, Urvashi Mohnani (Red Hat) | Hall 8 \| Room E | 🟣 AI/ML | alt |
| 15:25–15:55 | SIG Network: State of Networking for AI on K8s | D. Martin (RH), H. Meng (Google), N. Pinaeva (NVIDIA), E. Lev Ran (IBM) | E103-105 | 🔵 Network+AI | ⭐ |
| 15:25–15:55 | Addressing Non-Deterministic Scheduling: Node Readiness | A. Sundar Karuppasamy (Google) et al. | F002-005 | 🔵 Platform | alt |
| 16:00–16:30 | Enterprise-Scale Migrations Using Agentic Workflows | Alvaro Saurin, Jose M Navarro (Adobe) | TBD | 🟠 Platform+AI | ⭐ |
| 18:00+ | **KubeCrawl + CloudNativeFest** | — | Venue | 🎉 Social | ⭐⭐ |

### Mercoledì 25 Marzo

| Orario (CET) | Sessione | Speaker | Sala | Track | Priorità |
|---|---|---|---|---|---|
| 09:00–10:30 | Keynote Block: From Inference to Agents + AI Keynotes | Vari | Hall 12 | 🔵 Keynote | ⭐ |
| 11:00–11:30 | GPUs on K8s: What Happens When You Request gpu:1 | Gulcan Topcu, Daniele Polencic (LearnKube) | Hall 8 \| Room G | 🟣 AI/ML | ⭐ |
| 11:00–11:30 | Building Next Gen Multi-Cluster with Gateway API | Mike Morris (Microsoft), Alan Grosskurth (Google) | Hall 7 \| Room B | 🔴 Gateway API | alt |
| 12:00–12:30 | Sandbox Operator: MCP Tool Execution in K8s | Mingshan Zhao, Zhen Zhang (Alibaba Cloud) | Auditorium | 🔵 AI+MCP | ⭐ |
| 14:00–15:30 | Tutorial: DRA-matically Simple: On-Demand GPUs for MLOps | Doug Smith, Miguel Duarte Barroso (Red Hat) | Elicium 1 | 🟣 AI/ML | ⭐ |
| 14:30–15:00 | Introducing the AI Gateway Working Group in K8s | Morgan Foster, Nir Rozenbaum (Red Hat), Shachar Tal (Palo Alto) | E106-108 | 🔴 Gateway+AI | ⭐ |
| 16:00–16:30 | Open Source AI Ref Stack for EU Sovereign Cloud | Madhav Bhargava (SAP), Sanjay Chatterjee (NVIDIA) | TBD | 🟠 Emerging | ⭐ |
| 16:00–16:30 | Cloud Native PaaS To Space: Edge for Satellites | A. Karam Hankache (Thales), S. Weisz (POLITEHNICA) | TBD | 🟠 Emerging | alt |
| 16:30–17:00 | Envoy in the Era of Agentic Workloads (Maintainer) | Yan Avlasov (Google), Erica Hughberg (Tetrate) | G102-103 | 🔴 Envoy | ⭐ |

### Giovedì 26 Marzo

| Orario (CET) | Sessione | Speaker | Sala | Track | Priorità |
|---|---|---|---|---|---|
| 09:00–10:30 | Closing Keynotes + Lightning Talks finali | Vari | Hall 12 | 🔵 Keynote | ⭐ |
| 11:00–11:30 | Your Models Are Vulnerable: KitOps + KServe Zero-Trust | Brad Micklea (Jozu), Gavrish Prabhu (Nutanix) | Auditorium | 🟣 AI/ML | ⭐ |
| 11:00–11:30 | Virtual Power Plants: How They Work | LeRenzo Malcom, Mario Flores (Enpal) | Hall 8 \| Room E | 🟠 Emerging | alt |
| 12:00–12:30 | Make GenAI Production-Ready With K8s Patterns | Roland Huss (Red Hat), Bilgin Ibryam (Diagrid) | Hall 8 \| Room F | 🟣 AI/ML | ⭐ |
| 14:00–14:30 | Enterprise Challenges with MCP Adoption | Christian Posta (Solo.io) | Hall 7 \| Room C | 🔵 MCP | ⭐ |
| 14:00–14:30 | Intelligent Routing for Optimized Inference | Antonio Berben (Solo.io), Felipe Vicens (Telefonica) | Hall 7 \| Room B | 🔴 Gateway+AI | alt |
| 15:15–15:45 | Helm 4 Is Here (Maintainer Track) | Maintainer session | TBD | 🔵 Platform | ⭐ |
| 15:15–15:45 | 5000 K8s Clusters, 5 Min: Walmart Edge with Argo | Yug Gupta (Walmart) | Hall 8 \| Room D | 🟠 Emerging | alt |

### 🏪 Booth Time & EnvoyCon Theater (inclusi nel pass!)

Le sessioni EnvoyCon girano al **Cloud Native Theater** (Hall 1-5, Tram Zone) durante la conferenza principale — **incluse nel pass KubeCon Only**, non serve All-Access. Sono mini-talk da 20-25 min nello spazio Showcase. Il pranzo si serve nell'area Showcase, quindi si combinano perfettamente.

| Giorno | Slot | Durata | Cosa fare |
|---|---|---|---|
| **Mar 24** | 10:30–11:00 | 30 min | Primo giro Showcase, orientamento mappa booth |
| **Mar 24** | 12:30–14:30 | **2 ore** | 🥇 Slot migliore: pranzo + booth (AWS #700, Azure #200, Project Pavilion: Emissary, Envoy, Istio) |
| **Mar 24** | 15:00–15:25 | 25 min | Tappa rapida a booth mirato |
| **Mer 25** | 10:30–11:00 | 30 min | Giro mirato, booth mancati ieri |
| **Mer 25** | 12:30–14:00 | **1.5 ore** | 🔥 Pranzo + **EnvoyCon Theater**: Spotify Envoy Arch, MCP ext_proc (ING), AI Traffic (Bloomberg) |
| **Mer 25** | 15:30–16:00 | 30 min | Ultimo passaggio |
| **Gio 26** | 10:30–11:00 | 30 min | Ultimo giorno — sponsor fanno giveaway e demo extra |
| **Gio 26** | 12:30–14:00 | **1.5 ore** | Ultima chance: Project Pavilion (meno ressa), parla con maintainer Emissary/Envoy |

> **Totale: ~6-7 ore** di booth time senza sacrificare sessioni prioritarie.

### Sessioni EnvoyCon (Cloud Native Theater — gratuite, no pass speciale)

| Orario (CET) | Sessione | Speaker | Sala | Note |
|---|---|---|---|---|
| Mar–Gio vari | From ingress-nginx to Envoy Gateway at Zapier | Kalen Wessel (Zapier) | Hall 1-5 \| Tram Zone | Migrazione reale, lezioni apprese |
| Mar–Gio vari | The End of a Decade, the Start of an Age: Envoy Past/Present/Future | E. Hughberg (Tetrate), K. Nezdolii (Isovalent), Y. Avlasov (Google), R. Agrawal (Databricks), L. da Mata (Spotify) | Hall 1-5 \| Tram Zone | Panel retrospettiva 10 anni Envoy |
| Mar–Gio vari | Inside Spotify's Envoy Architecture: What We Learned the Hard Way | Leonardo da Mata (Spotify) | Hall 1-5 \| Tram Zone | Architettura production-grade |
| Mar–Gio vari | External Processing, Internal Leverage: MCP Tool Calls to REST with Envoy | Jens Kat (ING) | Hall 1-5 \| Tram Zone | 🔥 Envoy ext_proc + MCP in banca |
| Mar–Gio vari | Life After Ingress NGINX: Unify K8s Traffic In One Stack | Sponsor demo | Hall 1-5 \| Demo Theater | Contesto Ingress-NGINX retirement |

### Lightning Talks Rilevanti (Lunedì + durante la conferenza)

| Sessione | Speaker | Note |
|---|---|---|
| Envoy Today: What's New In Cloud-Native And AI Workload Traffic? | Karol Szwaj (Maintainer) | Update progetto Envoy |
| MCP Routing In Linkerd | Flynn (Linkerd) | MCP nel service mesh |
| Get To Where You're Going With kgateway | David Jumani (Maintainer) | kgateway 2.0, stesso spazio di Emissary |
| Evolving KServe: Unified Inference for Predictive + Generative AI | Yuan Tang (Maintainer) | KServe per model serving |

---

## 🔴 Sessioni Rilevanti per Emissary-ingress

### Contesto critico: Ingress-NGINX Retirement (Marzo 2026)

Con il ritiro di Ingress-NGINX, **Gateway API diventa lo standard de-facto**. Emissary implementa Gateway API e questo è il momento ideale per:
1. Capire dove va Gateway API (sessione Isovalent + Google)
2. Seguire il nuovo AI Gateway WG (Red Hat + Palo Alto) — potenziale integrazione per routing AI/MCP in Emissary
3. Vedere come Envoy si adatta ai workload agentici (ext_proc per MCP tool calls)
4. Confrontare con kgateway 2.0 che è nello stesso spazio competitivo

### Priorità per il contributo a Emissary

```mermaid
graph LR
    A[Gateway API: Ingress to the Future] -->|Standard| B[Emissary Gateway API support]
    C[AI Gateway WG] -->|Nuova spec| B
    D[Envoy Agentic Workloads] -->|ext_proc patterns| B
    E[MCP Tool Calls via Envoy<br/>ING Bank talk] -->|Real-world| B
    F[Ingress2Gateway 1.0] -->|Migration tool| G[Attrarre utenti ingress-nginx]
    B --> H[Contributi upstream<br/>Emissary + Gateway API]
    G --> H
```

---

## 📚 Risorse di Studio Pre-Conferenza

| Risorsa | URL | Perché |
|---|---|---|
| MCP Spec | `modelcontextprotocol.io` | Standard emergente, tema dominante |
| Kubeflow docs | `kubeflow.org/docs` | Trainer 2.0, KServe, Model Registry |
| Backstage docs | `backstage.io/docs` | IDP, plugin system, software catalog |
| Gateway API | `gateway-api.sigs.k8s.io` | Standard networking, Emissary lo implementa |
| Ingress2Gateway 1.0 | `kubernetes.io/blog` | Tool migrazione da Ingress a Gateway API |
| Kueue docs | `kueue.sigs.k8s.io` | GPU scheduling, fair-sharing |
| KServe docs | `kserve.github.io/kserve` | Model serving su K8s |
| Goose (MCP ref) | `github.com/block/goose` | Hands-on con MCP |
| Emissary docs | `emissary-ingress.dev` | Il progetto stesso |
| Envoy docs | `envoyproxy.io` | Foundation di Emissary |
| Schedule completo | `kccnceu2026.sched.com` | Tutte le sessioni |

---

## 🏗️ Setup

```bash
# Clona e vai
cd /Users/deepzima/zimafiles/dev/github/zima
git clone <this-repo-url>
cd zima-kcon-2026-roadmap

# Oppure se hai già scaricato i file:
cd /Users/deepzima/zimafiles/dev/github/zima/zima-kcon-2026-roadmap
git init
git add .
git commit -m "🚀 KubeCon EU 2026 roadmap + slides"
gh repo create zima-kcon-2026-roadmap --public --source=. --push
```

---

*Generato con Claude — Marzo 2026*
