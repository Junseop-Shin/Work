# Infrastructure

> 홈 서버 기반 자체 운영 인프라. 모든 외부 노출은 Cloudflare Tunnel 경유.

---

## 전체 네트워크 구조

```mermaid
graph LR
    User([🌐 User])
    GHA[⚙️ GitHub Actions]

    subgraph CF["☁️ Cloudflare"]
        DNS[DNS]
        TW[Tunnel\nWindows]
        TM[Tunnel\nMac Mini]
    end

    subgraph Vercel["▲ Vercel"]
        BG[boldgobynd]
    end

    subgraph Pages["☁️ Cloudflare Pages"]
        PR[profile]
    end

    User --> DNS
    DNS --> TW & TM & Vercel & Pages
    GHA -->|SSH :2222| TW
```

---

## Windows Server — 서비스

```mermaid
graph TB
    TW[Cloudflare Tunnel]

    subgraph PM2["📦 PM2"]
        seobi["seobi-chat\nseobi.nuclearbomb6518.com"]
    end

    subgraph TechFeed["🐳 Docker — TechFeed"]
        tf_api["API (NestJS)\ntechfeed-api.nuclearbomb6518.com"]
        tf_crawler[Crawler]
        tf_mongo[(MongoDB)]
        tf_redis[(Redis)]
        tf_es[(Elasticsearch)]
        tf_pg[(PostgreSQL\nTimescaleDB :3104)]
    end

    agent_win["hostmon-agent\nWindows 서비스"]

    TW --> seobi & tf_api

    tf_api --- tf_mongo & tf_redis & tf_es & tf_pg
    tf_crawler --- tf_mongo & tf_redis
```

kis-trader는 개발을 멈춘 상태라 그림에서 뺐다(컨테이너만 멈춘 채 남아 있음).

---

## Mac Mini — hostmon (모니터링)

```mermaid
graph TB
    TM[Cloudflare Tunnel]

    subgraph Hostmon["🐳 Docker — hostmon"]
        grafana["Grafana\nmonitoring.nuclearbomb6518.com"]
        gateway["OTLP gateway\notel.nuclearbomb6518.com"]
        clickhouse[(ClickHouse\nhostmon)]
    end

    agent_mac["hostmon-agent\nLaunchAgent"]
    mac_mem["mac-memory 스크립트\nLaunchAgent, 1분마다"]
    agent_win["hostmon-agent\nWindows"]
    slack[Slack]

    TM --> grafana & gateway
    agent_win -- "OTLP + 토큰" --> TM
    agent_mac --> gateway
    mac_mem -- "메모리 압력·스왑" --> gateway
    gateway --> clickhouse
    grafana --> clickhouse
    grafana -- 알림 --> slack
```

---

상세 정보 → [services.md](./services.md)
