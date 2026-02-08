# 프로젝트 핸드오버: Autonomous Multi-Vendor Network RAG Builder

## 1. 프로젝트 배경 및 목적

- **현황**: 다수의 네트워크 벤더(Extreme, Cisco, Arista 등)와 OS를 운영 중이며, NMS 알람 발생 시 대응 속도 향상이 필요함.
- **목적**: 벤더별 기술 문서(TechNotes)를 자율적으로 수집·분석하여, AI Agent가 즉시 실행 가능한 'Troubleshooting Playbook' (명령어, 진단 로직 포함)을 RAG(지식 베이스) 형태로 자동 구축함.
- **핵심 목표**: "사람이 문서를 읽고 정리하지 않는다." n8n과 LLM이 스스로 지식을 확장하는 파이프라인 구축.

## 2. 기술 스택 (Tech Stack)

- **Orchestration**: n8n (AI Agent Nodes, Workflow Automation)
- **Research/Scraping**: Firecrawl (Markdown 기반 웹 추출), Perplexity (최신 이슈 검색)
- **Intelligence**: Google Gemini 1.5 Pro (Brain), Perplexity (Search)
- **Storage**: GitHub (Markdown 파일 버전 관리), Pinecone (Vector DB - text-embedding-004)

## 3. 타겟 데이터 및 우선순위

### 3.1 벤더 현황

- **L2/L3 (83.9%)**: Extreme (EXOS, VOSS) - 최다 보유 / CISCO (NXOS, IOS-XE) - 표준 수집 대상.
- **L4/L7 (2.1%)**: Radware, F5 (TMOS).
- **Security (4.7%)**: Fortinet (FortiOS), Juniper (JUNOS).

### 3.2 수집 우선순위 (Event Categories)

1. **H/W Event (P1)**: 장비/모듈 Down, FAN/Power Fail 등 하드웨어 물리 장애.
2. **성능 Event (P2)**: CPU, Memory, Throughput, 온도 등 성능 임계치 초과.
3. **Information Event (P3)**: Routing (BGP/OSPF/IS-IS) 인접성 Down, HA Failover 등.

## 4. 데이터 구조화 요구사항 (RAG Schema)

수집된 지식은 반드시 아래 Markdown 포맷으로 표준화하여 저장해야 함.

```markdown
---
Vendor: "{Vendor_Name}"
OS: "{OS_Type}"
Event_Code: "{Log_Message_ID}"
Category: "{H/W | Perf | Routing}"
---

# Event: {Event_Description}

## 1. 설명 (Description)

- 로그의 정의 및 서비스 영향도 기술.

## 2. 진단 명령어 (Diagnostic CLI)

- AI Agent가 장비 접속 후 실행할 명령어 리스트 (예: show ip bgp sum).

## 3. 판단 로직 (Decision Criteria)

- 결과값 분석 로직 (예: "State가 Idle이면 물리 계층 확인").

## 4. 조치 방법 (Action Items)

- 최종 조치 가이드 및 에스컬레이션 기준.
```

## 5. 차기 고도화 요구사항 (Google Gemini 단계)

1. **Multi-Step Research**: 공식 문서에 해결책이 없는 경우 Perplexity를 활용해 벤더 버그 리포트(Known Issues)까지 통합 검색할 것.

2. **Context Synthesis**: 수천 장의 PDF/HTML을 하나의 정제된 Playbook으로 요약할 때, 장비 모델별 명령어 차이점을 구분하여 작성할 것.

3. **Self-Correction Loop**: 생성된 Markdown 파일이 구문 오류가 있거나 명령어가 부정확할 경우, AI가 스스로 검증하고 수정하는 로직 포함.

## 6. 환경 설정 (.env Sample)

```
# AI Providers
GOOGLE_GEMINI_API_KEY=your_key
PERPLEXITY_API_KEY=your_key

# Tools
FIRECRAWL_API_KEY=your_key
GITHUB_TOKEN=your_token
GITHUB_OWNER=your_id
GITHUB_REPO=network-rag-knowledge
```
