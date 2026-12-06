# 🚕 Catxi Backend

가톨릭대학교 학생들을 위한 실시간 택시 합승 플랫폼의 백엔드 서비스입니다.

<img width="2000" height="1200" alt="Catxi 서비스 화면" src="https://github.com/user-attachments/assets/4ec1163c-5ad4-4660-851e-f84b1b70102d" />

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 운영 기간 | 2024.08 ~ 2025.11 (15개월) |
| 규모 | 가입자 5,600 · MAU 4,500 · 일 메시지 1,400 |
| 팀 | 백엔드 4명 |
| 담당 | 채팅 전달, FCM 알림, 배포·모니터링 |
| 핵심 기술 | Spring Boot 3.3, Java 17, MySQL 8, Redis Streams, Firebase Cloud Messaging |

실시간 채팅, 합승 매칭, 위치 공유, 오프라인 사용자 알림을 제공합니다.

## 해결한 문제

### 알림이 누락되면 약속이 흔들린다

기존에는 메시지 저장과 Redis 발행이 API 요청 안에서 함께 처리됐습니다. 발행이 지연되면 사용자 응답도 늦어졌고, 발행 직후 서버가 종료되면 전달 요청이 사라졌습니다. 재접속 후 이전 대화가 보이지 않는 문제도 있었습니다.

### 저장과 전달을 분리했다

메시지와 전달 요청을 같은 DB 트랜잭션에 저장하고, 별도 worker가 이를 가져가 Redis Pub/Sub과 Redis Streams로 전달하도록 바꿨습니다. worker가 상태를 기록하기 전에 종료될 수 있으므로 최소 한 번 전달을 허용하고, 클라이언트가 `messageId`로 중복을 제거합니다. 재접속 시에는 `afterMessageId`로 누락 구간을 조회해 실시간 수신분과 병합합니다.

## 구조

![Catxi API·worker·Redis·FCM 구조](docs/assets/evidence/architecture.png)

```mermaid
flowchart LR
  client[클라이언트] --> api[module-api]
  api -->|메시지와 전달 요청 저장| db[(MySQL)]
  worker[module-worker] -->|전달 요청 조회·상태 갱신| db
  worker -->|채팅 이벤트| redis[(Redis Pub/Sub)]
  redis -->|접속 중인 API| api
  worker -->|푸시 작업| stream[(Redis Streams)]
  stream --> worker
  worker -->|푸시| fcm[Firebase Cloud Messaging]
  fcm --> client
```

- API: HTTP, WebSocket, 메시지·전달 요청 저장
- worker: Redis 발행, FCM 전송, 재시도·중복 정리
- Redis Streams: FCM 소비 그룹과 미처리 메시지 재할당
- DB Outbox: 전달 요청의 유일한 기록

## 검증 결과

| 항목 | 결과 |
| --- | --- |
| 장애 6종 | 완료율 100%, 누락 0 |
| 내부 재처리 중복 | 최대 392건, 사용자 노출 0 |
| 실제 FCM 전송 | HTTP v1 200, outbox `SENT`, 웹 클라이언트 수신 |
| FCM 재시도 | 0 |
| 32명·15분 전달 p95 | 601.2ms → 265.4ms |

![Outbox 적체 추이](docs/assets/evidence/outbox-backlog.png)
![장애 중 전달 완료](docs/assets/evidence/worker-stop-fanout.png)

검증 환경과 한계는 [검증 근거](docs/operations/evidence.md)에 정리했습니다. 실제 FCM은 웹 클라이언트 1개 기준이며 Android/iOS 실기기와 APNs는 아직 검증하지 않았습니다.

## 실행

```bash
./gradlew :module-api:bootRun
./gradlew :module-worker:bootRun
```

Docker Compose 구성은 [`compose.yml`](compose.yml)을 참고하세요. 상세 구조는 [`docs/architecture/overview.md`](docs/architecture/overview.md)에 있습니다.

## 링크

- [시연 영상](https://www.youtube.com/watch?v=NIe5v-ktkUI)
- [검증 근거](docs/operations/evidence.md)
- [아키텍처 개요](docs/architecture/overview.md)

## 검증의 한계

- 운영 기간과 MAU·가입자 수는 서비스 운영 기록 기준입니다.
- 성능 수치는 로컬 재현 환경의 결과이며 운영 트래픽 전체를 대표하지 않습니다.
- FCM 실제 수신은 웹 클라이언트 1개 기준입니다.
