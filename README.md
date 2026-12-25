# ☁️ knock_back_server

> **KNOCK** — 영화·공연예술 개봉일 리마인드 서비스의 **비즈니스 로직 및 API 서버** · 백엔드 단독 설계·구현

[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4.1-6DB33F?logo=springboot)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Heroku](https://img.shields.io/badge/Deploy-Heroku-430098?logo=heroku&logoColor=white)](https://heroku.com)
[![Elasticsearch](https://img.shields.io/badge/Elasticsearch-7.x-orange?logo=elasticsearch)](https://www.elastic.co/elasticsearch/)
[![New Relic](https://img.shields.io/badge/Monitoring-New_Relic-1CE783?logo=newrelic&logoColor=white)](https://newrelic.com)

> 📌 KNOCK 서비스는 종료되었으며, 코드는 공개해 두었습니다.

---

## 🔍 소개

`knock_back_server`는 [KNOCK](https://github.com/keaunsolNa/Knock) 서비스의 **중앙 API 서버**입니다.
유저 인증·콘텐츠 구독·푸시 알림·콘텐츠 검색 등 핵심 비즈니스 로직을 담당하며, [`knock_crawling`](https://github.com/keaunsolNa/knock_crawling)에서 수집한 데이터를 기반으로 PWA 클라이언트와 통신합니다.

> 💡 본 서버는 **백엔드 단독으로 설계·구현**한 사이드 프로젝트입니다. 실제 운영 환경(Heroku 512MB 한정 Dyno)에서 발생한 메모리 이슈를 직접 트러블슈팅한 결과까지 [아래](#-트러블슈팅)에 정리해 두었습니다.

---

## 🛠️ 기술 스택

| 영역 | 스택 / 기술 |
|---|---|
| 언어 / 빌드 | Java **21** (toolchain) · Gradle |
| 프레임워크 | Spring Boot **3.4.1** · Spring Security · Spring HATEOAS · WebFlux |
| 인증 | OAuth2 Client / Resource Server · JWT (`jjwt 0.12.3`) — Access(in-memory) + Refresh(HttpOnly·Secure Cookie) 이중 토큰 |
| 알림 | Firebase Admin SDK **9.4.1** (FCM) |
| 데이터 저장 | Spring Data Elasticsearch **5.4.1** (Bonsai 7.x) · H2 (로컬) |
| 크롤링 보조 | Selenium **4.27.0** · jsoup **1.15.3** · Reflections **0.9.12** |
| 모니터링 | New Relic Java Agent (Gradle task로 자동 다운로드) |
| 배포 | Heroku Web Dyno · `Procfile` 기반 |

---

## 🧩 주요 기능

| 기능 | 설명 |
|---|---|
| 🔐 SSO 로그인 | 카카오 · 네이버 · 구글 OAuth2 — **Strategy 패턴**으로 3종 제공자 분리 |
| 🪪 JWT 이중 토큰 | Access(메모리) + Refresh(HttpOnly·Secure Cookie) 구조로 XSS·CSRF 동시 방어 |
| 📅 구독 / D-day 알림 | 개봉일 기준 디데이 푸시 예약, 매일 오전 9시 일괄 발송 |
| 🔎 콘텐츠 검색 | Elasticsearch 7.x + Nori 한국어 분석기 기반 비정형 콘텐츠 검색 |
| 🧠 추천 | 사용자 관심·구독 이력 기반 추천 |
| 📬 푸시 발송 | Firebase Admin SDK로 디바이스 토큰 기반 발송 |
| 📈 운영 모니터링 | New Relic Java Agent로 응답 시간·메모리·에러율 수집 |

---

## 🧭 시스템 아키텍처

```mermaid
flowchart LR
    U[KNOCK 사용자<br/>PWA] -->|HTTPS| FE[프론트엔드<br/>Next.js · Vercel]
    FE -->|REST + JWT| BE[knock_back_server<br/>Spring Boot 3.4.1]
    CR[knock_crawling<br/>Python · Selenium] -->|Index| ES[(Elasticsearch<br/>Bonsai)]
    BE -->|Search / Read| ES
    BE -->|Push Token| FCM[(Firebase Cloud<br/>Messaging)]
    FCM -.->|D-day Push| U
    BE -->|OAuth2 Code Flow| IDP[Kakao / Naver / Google]
    BE -->|Metrics| NR[(New Relic)]
```

---

## 🎯 핵심 설계 결정

### 1. **Strategy 패턴 — OAuth2 소셜 로그인 3종 분리**
Kakao · Naver · Google 3개 제공자의 토큰 교환·프로필 조회 방식이 모두 달라, 공통 인터페이스를 추출하고 각 구현체를 분리. 신규 제공자 추가 시 기존 코드 무수정.

```
OAuth2LoginStrategy (interface)
├── KakaoLoginStrategy
├── NaverLoginStrategy
└── GoogleLoginStrategy
```

### 2. **JWT 이중 토큰 — Access(in-memory) + Refresh(HttpOnly·Secure Cookie)**
- **Access Token**: 짧은 만료시간, 메모리 보관 → XSS 노출 시 피해 최소화
- **Refresh Token**: HttpOnly + Secure 쿠키 → JS 접근 차단, HTTPS 전용
- 재발급 시 Refresh도 함께 회전(Rotation)하여 탈취 시 만료 보장

### 3. **AOP 기반 성능 로깅**
모든 서비스 레이어 호출에 AOP로 실행 시간 측정 로깅을 적용해, 운영 중 병목 구간을 사후 분석 가능하도록 구성.

### 4. **Reflections 기반 동적 등록**
일부 도메인(예: 알림 발송 전략)에서 Reflections를 활용해 구현체를 런타임에 자동 수집·등록. 신규 구현체 추가 시 등록 코드 수정 불필요.

---

## 🛠️ 트러블슈팅

### Heroku R14 (Memory quota exceeded) — 512MB Dyno에서의 메모리 안정화

**증상**: Heroku 무료 등급 Web Dyno(512MB) 환경에서 운영 중 주기적으로 R14 에러 발생, 응답 지연 → 강제 재시작 반복.

**원인 분석**:
1. 기본 G1GC가 512MB 환경에서 Young Gen을 충분히 확보하지 못해 GC 빈도 증가
2. FCM 일괄 발송 스케줄러가 한 시점에 다수의 사용자 토큰을 메모리에 적재
3. Elasticsearch 클라이언트 커넥션 풀이 과도하게 유지됨

**해결**:
1. **JVM 옵션 튜닝**: `-Xmx300m`으로 힙 상한 설정 (512MB 한도 초과 방지) + G1GC 명시
2. **스케줄링 로직 분산**: 일괄 발송을 사용자 단위 청크로 나눠 메모리 피크 감소
3. **리소스 재사용**: ES 클라이언트 싱글톤화, 불필요한 Bean 정리

**결과**: R14 에러 0건으로 안정화, Web Dyno 단일 인스턴스로 운영 가능.

---

## 🗂️ 디렉터리 구조

```
knock-back-server/
├── src/main/java/org/knock/
│   ├── controller/   # REST API · HATEOAS 응답
│   ├── service/      # 비즈니스 로직 (AOP 성능 로깅 적용)
│   ├── repository/   # Spring Data Elasticsearch
│   ├── security/     # OAuth2 Strategy · JWT 이중 토큰
│   ├── notification/ # FCM 발송 · D-day 스케줄러
│   └── config/       # Spring Security · Web · ES 설정
├── newrelic/         # New Relic Agent (gradle task로 다운로드)
├── Dockerfile        # 운영 빌드
├── Dockerfile.dev    # 로컬 개발 빌드
├── Procfile          # Heroku 실행 설정
└── build.gradle
```

---

## ⚙️ 실행 방법

### 1. 환경 변수 설정
Heroku에 설정된 값과 동일한 환경을 `.env` 또는 시스템 환경 변수로 등록합니다 (OAuth2 클라이언트 ID/Secret, Bonsai URL, FCM 키 등).

### 2. New Relic Agent 다운로드 (최초 1회)
```bash
./gradlew downloadNewrelic unzipNewrelic
```

### 3. 실행
```bash
./gradlew bootRun
```

---

## ☁️ 배포 정보 (운영 당시)

- **플랫폼**: Heroku Web Dyno
- **스토리지**: Elasticsearch (Bonsai Addon)
- **외부 연동**:
  - `knock_crawling`: 콘텐츠 크롤링 (ES 인덱싱)
  - FCM: 푸시 알림 전송
  - OAuth2: Kakao · Naver · Google
  - New Relic: 운영 모니터링

---

## 🔗 관련 서비스

- 🛎️ [KNOCK 메인 레포지토리](https://github.com/keaunsolNa/Knock)
- 🤖 [KNOCK 크롤링 서버 레포지토리](https://github.com/keaunsolNa/knock_crawling)
- 📄 [KNOCK 소개 페이지 (Notion)](https://www.notion.so/1d0eb6c84ddd80da9dece7e09ec68c77)

---

## 🧑‍💻 개발자

| 이름  | 역할 | GitHub |
|-----|---|---|
| 나큰솔 | 백엔드 단독 설계·구현 | [@keaunsolNa](https://github.com/keaunsolNa) |

---

## 📄 라이선스

MIT License © 2025 keaunsolNa — 전문은 [`LICENSE`](./LICENSE) 참조.
