# 검증 근거

> 서비스 운영 2024.08–2025.11, 재현 검증 2026-10–12.

## 1. 서비스 맥락

- 캠퍼스 주변 택시 합승 서비스
- 백엔드 4명, 본인은 채팅 전달·FCM 알림·배포·모니터링 담당
- 운영 규모: 가입자 5,600, MAU 4,500, 일 메시지 1,400
- 핵심 사용자 문제: 앱을 닫은 동안 알림이 누락되면 출발 약속이 흔들리고, 재접속 후 이전 대화가 보이지 않음

## 2. 전달 구조

- 메시지와 전달 요청을 같은 DB 트랜잭션에 저장
- worker가 전달 요청을 임대해 Redis Pub/Sub으로 채팅을 발행
- FCM은 Redis Streams 소비 그룹으로 전송하고, 미처리 메시지는 유휴 시간 기준으로 재할당
- 중복 전달은 `messageId` 기준으로 클라이언트에서 제거
- worker가 발행 후 상태를 저장하기 전에 종료되는 경계는 최소 한 번 전달로 처리

## 3. 장애 복구 검증

조건: 로컬 API 1대, worker 1대, MySQL·Redis, 4인 방, 56 WebSocket, 장애·복구 포함 180초.

| 주입 장애 | 완료율 | 내부 중복 | 누락 |
| --- | ---: | ---: | ---: |
| worker 중지 | 100% | 0 | 0 |
| worker → MySQL 단절 | 100% | 8 | 0 |
| worker → Redis reset | 100% | 32 | 0 |
| worker → Redis 지연 | 100% | 0 | 0 |
| worker lease 중첩 | 100% | 392 | 0 |
| 발행 중 강제 종료 | 100% | 56 | 0 |

- 완료율 100%, 누락 0
- 중복은 재처리 결과이며 사용자에게는 노출되지 않음
- exactly-once가 아니라 at-least-once이며, 클라이언트 중복 제거 계약이 필요

![worker 중지 중 fanout 완료](assets/evidence/worker-stop-fanout.png)

## 4. 실제 FCM 전송 검증

- Firebase 서비스 계정으로 OAuth 토큰 발급
- 실제 웹 클라이언트에서 FCM 등록 토큰 발급
- FCM HTTP v1 전송: HTTP 200
- `fcm_outbox` 상태: `SENT`, retry 0
- 웹 클라이언트에서 메시지 수신 확인

검증 범위:

- 웹 클라이언트 1개
- Android/iOS 실기기와 APNs 미검증
- 대량 전송 rate limit과 provider latency 미검증
- provider 접수와 사용자 수신은 별개이므로 `SENT`만으로 기기 도달을 주장하지 않음

## 5. 부하·전달 지연

| 조건 | 전달 p95 | 완료 |
| --- | ---: | ---: |
| 250ms 고정 poll | 601.2ms | 960/960 |
| Redis Pub/Sub 알림 + poll fallback | 265.4ms | 960/960 |

32명, 900초, 프록시 경유 조건입니다. 고정 poll 대기를 줄이기 위해 커밋 후 wake-up 신호를 보내고, 신호 유실 시 250ms poll을 fallback으로 유지합니다.

![전달 p95](assets/evidence/delivery-p95.png)

## 6. 한계

- 로컬 4 CPU 환경이며 운영 인스턴스 전체를 대표하지 않음
- MAU·가입자 수는 운영 기록 기준
- 실제 FCM은 단일 웹 클라이언트 검증
- exactly-once를 보장하지 않음
- 다중 API·다중 worker의 리더 선출과 임계값 동기화는 추가 검증 필요

## 7. 관련 문서

- [아키텍처 개요](../architecture/overview.md)
- [README](../../README.md)
