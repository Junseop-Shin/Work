# Services — 호스트별 배포/운영 현황

> 마지막 확인: 2026-12-13
> 홈 서버 서비스의 외부 노출은 Cloudflare Tunnel 경유 (포트 직접 오픈 없음, SSH 2222만 예외)

---

## Windows Server (배포 PC)

| 항목 | 내용 |
|------|------|
| 호스트명 | → `secrets/credentials.md` |
| 내부 IP | → `secrets/credentials.md` |
| 외부 접근 | DDNS — `windows.nuclearbomb6518.com` (SSH는 터널이 아니라 2222 포트 직접 연결) |
| OS | Windows 10 |
| 프로세스 관리 | PM2 + Windows Task Scheduler (`PM2-Resurrect`, 로그인할 때 홈 폴더에서 `pm2 resurrect`) |
| 컨테이너 | Docker Desktop. VM 메모리 상한 4GB (`%USERPROFILE%\.wslconfig`: `memory=4GB`, `autoMemoryReclaim=gradual`) |
| 재부팅 | 자동 로그인 (Sysinternals Autologon, 2026-12-13 설정, 비밀번호는 LSA에 암호화 저장). 로그인돼야 Docker와 PM2가 뜨고, 터널과 hostmon-agent는 서비스라 로그인 없이 뜬다. 설정 후 재부팅으로 확인한 적은 아직 없다 |
| 터널 | Cloudflare Tunnel `windows` (UUID → `secrets/credentials.md`), Windows 서비스 `cloudflared` |

### 포트별 서비스

| 포트 | 서비스 | 스택 | 외부 도메인 | 프로세스 |
|------|--------|------|-------------|----------|
| `22` (외부 `2222`) | SSH | OpenSSH | `windows.nuclearbomb6518.com:2222` | — |
| `3002` | **seobi-chat** | Node.js | `seobi.nuclearbomb6518.com` | PM2 (`seobi-chat`) |
| `3100` | **techfeed-api** | NestJS + Docker | `techfeed-api.nuclearbomb6518.com` | Docker (`techfeed-api`) |

techfeed-api는 루트 경로에 404를 돌려주는 게 정상이다.

### techfeed DB 컨테이너 (Docker)

> SSH 터널(`db-open`)로 Mac에서 접근 가능

| 포트 | 컨테이너 | 스택 | 용도 | DB 접속 정보 |
|------|---------|------|------|-------------|
| `3101` | `techfeed-mongodb` | MongoDB 7 | 콘텐츠 (블로그/유튜브/채용공고) | `mongodb://localhost:3101/techfeed` |
| `3102` | `techfeed-elasticsearch` | Elasticsearch 9 | 콘텐츠 검색 인덱스 | `http://localhost:3102` |
| `3103` | `techfeed-redis` | Redis 7 | 랭킹 캐시, BullMQ 큐 | `localhost:3103` |
| `3104` | `techfeed-postgres` | TimescaleDB (pg15) | users, bookmarks, subscriptions, events (techfeed) / kis-trader data (kistrader DB) | `postgresql://techfeed:<password>@localhost:3104/techfeed` (→ `secrets/credentials.md`) |

### kis-trader (개발 중단)

개발을 멈춘 상태다. 컨테이너 7개(`kis-trader-*`)는 멈춘 채 남아 있고, 터널 경로와 DNS(`trader`, `trader-api`)는
2026-12-13에 지웠다. 개발을 다시 하게 되면 그때 경로와 DNS를 새로 만든다. 데이터는 techfeed-postgres의
`kistrader` 데이터베이스에 있다.

### hostmon 에이전트

Windows 서비스 `hostmon-agent` (OpenTelemetry Collector, `C:\hostmon`). 호스트 지표와 컨테이너 지표를
`otel.nuclearbomb6518.com`으로 보낸다. 구성은 아래 Mac Mini의 hostmon 스택 참고.

Docker가 없으면 `docker_stats` 때문에 수집기가 시작하지 못하고 종료한다. 그래서 서비스 복구 동작을 1분 뒤 재시작으로
두고 `failureflag`도 켰다. 재부팅 뒤 로그인해서 Docker가 뜨면 에이전트도 따라 뜬다.

Docker Desktop은 SSH에서 `docker desktop start`로 켜면 SSH 명령이 끝날 때 같이 꺼진다. 사용자 세션에서 켜야 하므로
`schtasks /create ... /it`로 예약 작업을 만들어 실행하고 지운다.

### PM2 프로세스 현황

| id | name | 상태 |
|----|------|------|
| 3 | seobi-chat | online |

### Cloudflare Tunnel ingress (Windows)

```yaml
- windows.nuclearbomb6518.com      → ssh://localhost:22
- seobi.nuclearbomb6518.com        → http://localhost:3002
- techfeed-api.nuclearbomb6518.com → http://localhost:3100
```

설정 파일 `C:\Users\<user>\.cloudflared\config.yml`. 바꾼 뒤에는 `cloudflared tunnel --config <파일> ingress validate`로
먼저 확인하고 `net stop cloudflared && net start cloudflared`로 재시작한다.

---

## Mac Mini (로컬)

| 항목 | 내용 |
|------|------|
| 역할 | 개발 머신 + 모니터링 서버 |
| 프로세스 관리 | Docker Compose |
| 터널 | Cloudflare Tunnel `mac` (UUID → `secrets/credentials.md`). 사용자 LaunchAgent `com.cloudflare.cloudflared` 하나로 실행, 설정은 `~/.cloudflared/config.yml`. 재시작: `launchctl kickstart -k gui/$(id -u)/com.cloudflare.cloudflared` (2026-11-15 통일, cloudflared 2026.11.0부터 `tunnel run` 인자가 필요해 홈브루 서비스는 쓰지 않음) |

### hostmon 스택 (모니터링)

2026-12-13에 Prometheus 스택(devops-monitor)을 내리고 바꿨다. 레포는 `Projects/devops-monitor`의 `clickhouse/`이고,
예전 Prometheus 코드는 기록용으로 남겨 두었다(배포 워크플로는 꺼 둠).

```mermaid
flowchart LR
  WA["Windows hostmon-agent"] -- "OTLP + Bearer 토큰" --> OT["otel.nuclearbomb6518.com"] --> GW[gateway]
  MA["Mac hostmon-agent"] --> GW --> CH[("ClickHouse hostmon")]
  GF[Grafana] --> CH
  GF -- 알림 --> SL[Slack]
```

| 포트 | 컨테이너 | 역할 | 외부 도메인 |
|------|---------|------|------------|
| `3000` | hostmon-grafana-1 | 대시보드(호스트 개요, 컨테이너), Slack 알림 5개 | `monitoring.nuclearbomb6518.com` |
| `4319` | hostmon-gateway-1 | OTLP 수신, ClickHouse에 쓰는 유일한 경로 | `otel.nuclearbomb6518.com` |
| — | hostmon-clickhouse-1 | 지표 저장 (DB `hostmon`, 보관 15일) | 내부 only |

- 모든 포트는 `127.0.0.1` 바인딩
- 맥 에이전트는 LaunchAgent `com.nuclearbomb6518.hostmon-agent`. 호스트·컨테이너 지표와 사이트 응답(profile, seobi, techfeed-api)을 확인한다
- 에이전트는 두 호스트 모두 네이티브로 돈다. Docker Desktop 안에서 재면 VM 수치가 나오기 때문이다
- 맥 메모리는 LaunchAgent `com.nuclearbomb6518.hostmon-mac-memory`가 1분마다 보내는 값을 쓴다. `memory_pressure` 여유율과 스왑 사용량이다. 수집기 값은 파일 캐시까지 사용량에 넣어 20%p 넘게 높게 나온다
- 실행: `cd clickhouse && docker compose --env-file ../.env --env-file .env up -d`

### Cloudflare Tunnel ingress (Mac)

```yaml
tunnel: <mac-tunnel-uuid>  # → secrets/credentials.md
ingress:
  - mac.nuclearbomb6518.com        → ssh://localhost:22
  - monitoring.nuclearbomb6518.com → http://localhost:3000
  - otel.nuclearbomb6518.com       → http://localhost:4319
```

---

## Cloudflare Pages

| 서비스 | 도메인 | 레포 |
|--------|--------|------|
| **profile** | `profile.nuclearbomb6518.com` (`profile-a23.pages.dev`) | `Junseop-Shin/profile` |

> 2026-12-13에 Windows PM2에서 옮겼다. Git 연동이라 `main`에 머지하면 Cloudflare가 빌드한다
> 설정: Root `next`, Build `npm ci && npm run build`, Output `out`, `NODE_VERSION=22`, `SKIP_DEPENDENCY_INSTALL=1`
> `SKIP_DEPENDENCY_INSTALL`은 레포 루트의 구 SPA `yarn.lock` 때문에 Cloudflare가 yarn을 고르는 걸 막으려고 넣었다

---

## Vercel

| 서비스 | 도메인 | 레포 |
|--------|--------|------|
| **boldgobynd** (studiobold) | `boldgobynd.vercel.app` | `Junseop-Shin/boldgobynd` |

> Vercel 환경변수 `NEXT_PUBLIC_INGESTOR_URL`은 ingestor를 내리면서 쓰이지 않는다. 대시보드에서 지우고 다시 배포해야 한다(아직 안 함)

---

## DB 접속 (개발 환경)

> Mac에서 `db-open` 명령 실행 후 아래 정보로 연결

```bash
db-open    # PostgreSQL:5432 + Redis:6379 + ES:9200 SSH 터널 오픈
db-close   # 터널 닫기
db-status  # 터널 상태 확인
```

| DB | 툴 | Host | Port | DB명 | User | Password |
|----|-----|------|------|------|------|----------|
| PostgreSQL (techfeed) | DBeaver | localhost | 5432 | techfeed | techfeed | → `secrets/credentials.md` |
| PostgreSQL (kistrader) | DBeaver | localhost | 5432 | kistrader | kistrader | GitHub Secret: `POSTGRES_PASSWORD` |
| MongoDB (techfeed) | Compass | localhost | 3101 | techfeed | — | — |
| Redis (techfeed) | RedisInsight | localhost | 6379 | — | — | — |
| Elasticsearch (techfeed) | Elasticvue | localhost | 9200 | — | — | — |

> MongoDB는 Compass 내 SSH 터널로 별도 연결 (`windows.nuclearbomb6518.com:2222`)

---

## 배포 방식 요약

| 서비스 | CI/CD | 배포 방법 |
|--------|-------|-----------|
| techfeed-api | GitHub Actions (push to main) | SSH → docker compose up --build |
| techfeed-crawler | GitHub Actions (push to main) | SSH → docker compose up --build |
| seobi-chat | GitHub Actions (push to main) | SSH → tar 전송 → pm2 reload |
| profile | Cloudflare Pages Git 연동 | main 머지 시 자동 빌드 |
| boldgobynd | Vercel (push to main 자동) | — |
| hostmon | 수동 | `clickhouse/`에서 docker compose up, 에이전트는 설치 스크립트 |

---

## 내린 서비스 (2026-12-13)

| 서비스 | 처리 |
|--------|------|
| storybook (my-ui-lib) | PM2·터널·DNS 삭제, `Storybook Build & Deploy` 워크플로 비활성화. npm 패키지 배포는 유지 |
| lotto-oracle | 컨테이너·터널·DNS 삭제, `Deploy to Home Server` 워크플로 비활성화 |
| devops-monitor (Prometheus 스택) | 맥·Windows 컨테이너와 데이터 삭제(백업 없음), 워크플로 2개 비활성화. hostmon으로 대체 |
| ingestor | devops-monitor와 함께 삭제, DNS 삭제 |

Windows `C:\Users\<user>\Projects`의 profile, storybook, lotto-oracle, devops-monitor 소스 폴더도 지웠다.
`PM2-Resurrect`가 `profile\next`로 이동한 뒤 PM2를 띄우고 있어서 그 폴더가 잠겨 있었다. 시작 폴더를 홈으로 바꿨다.

ingestor로 보내던 방문 이벤트(페이지뷰, 채팅)는 대체 없이 끝났다. hostmon은 인프라 지표만 모은다. 각 앱의
`lib/analytics.ts`는 `NEXT_PUBLIC_INGESTOR_URL`이 비어 있으면 아무것도 보내지 않는다. seobi-chat은 GitHub 시크릿을
지우고 다시 배포했다. 남은 곳은 Vercel의 boldgobynd다.

## 자원 정리 (2026-12-13)

| 대상 | 처리 | 결과 |
|------|------|------|
| Windows 메모리 | Docker VM 상한 4GB, 3개월 만에 재부팅 | 사용률 94% → 63% |
| Windows 디스크 | 빌드 캐시 삭제, `fstrim` 후 diskpart로 `docker_data.vhdx` 압축 | vhdx 35.1GB → 13.4GB, C: 여유 67.7GB → 89.4GB |
| 맥 디스크 | Docker 빌드 캐시, 안 쓰는 이미지, 멈춰 있던 맥 techfeed 사본(컨테이너·볼륨) 삭제 | 사용 283GB → 236GB (66% → 55%) |
| 맥 디스크 | npm 캐시, Xcode DerivedData, pip·CocoaPods 캐시 삭제 | 사용 235GB → 218GB (51%) |
| 터널 설정 백업 | 맥·Windows의 `config.yml.bak-*` 삭제 | |

vhdx는 안의 데이터를 지워도 저절로 줄지 않는다. 다시 줄이려면 Docker VM 안에서 `fstrim -av`를 실행하고
(`docker run --rm --privileged --pid=host alpine:3 nsenter -t 1 -m -- fstrim -av`), Docker를 멈춘 뒤
diskpart에서 `attach vdisk readonly` → `compact vdisk`를 한다.

---

## 미배포 프로젝트

| 프로젝트 | 상태 |
|---------|------|
| techfeed (mobile) | EAS 빌드 (internal APK 배포), 기능 개발 진행 중 |
| my-ui-lib | npm 패키지 배포 (storybook 호스팅은 내림) |
