# SSUKSSUK

> 센서 데이터 실시간 수집부터 자동 급수·영양 제어, AI 식물 상태 분석까지 제공하는 엣지 IoT 스마트 식물 재배 플랫폼

<p align="center">
  <img src="Docs/images/home_screen.jpg" width="280" alt="SSUKSSUK 홈 화면" />
</p>

## 1. 프로젝트 요약

SSUKSSUK은 식물 관리에 필요한 온도, 습도, 수위, 영양 농도를 실시간으로 수집하고, 식물 종별 적정 범위를 벗어나면 사용자에게 알리거나 펌프를 제어하여 환경을 복구하는 서비스입니다.

단순한 모바일 CRUD 서비스가 아니라 다음 시스템을 하나의 데이터 흐름으로 연결했습니다.

- React Native 모바일 애플리케이션
- Spring Boot API 및 MQTT 메시지 처리 서버
- Jetson Nano 기반 카메라·AI 추론·게이트웨이
- STM32 기반 센서 및 액추에이터 제어
- MQTT, Redis, MySQL, S3
- Jenkins, Docker Compose, Prometheus, Grafana, Loki

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2026.01 ~ 2026.02 |
| 팀 구성 | 6명 |
| 플랫폼 | Android + Jetson Nano + STM32 |
| 백엔드 | Java 17, Spring Boot 3.5.7, Spring Data JPA, Spring Security |
| 메시징·실시간 | MQTT, Redis Pub/Sub, SSE |
| 저장소 | MySQL 8.0, Redis 7, AWS S3 |
| 운영 | Docker Compose, Jenkins, Nginx, Prometheus, Grafana, Loki |

### 백엔드 관점의 한 문장

> 불안정한 네트워크와 물리 디바이스가 포함된 환경에서 메시지 중복, 명령 응답, 데이터 정합성, 실시간 상태 전파를 다룬 IoT 백엔드 시스템입니다.

---

## 2. 해결하려는 문제

일반적인 식물 관리 서비스는 사용자가 직접 상태를 확인하고 물이나 영양분을 공급해야 합니다. SSUKSSUK은 이 과정을 자동화하기 위해 다음 문제를 해결하고자 했습니다.

1. 여러 센서가 생성하는 데이터를 지속적으로 수집하고 이력으로 보관한다.
2. 식물 종마다 다른 적정 환경 범위를 기준으로 이상 상태를 판단한다.
3. 서버가 내린 제어 명령이 실제 디바이스에서 수행됐는지 확인한다.
4. 네트워크에서 같은 메시지가 재전송돼도 데이터를 중복 처리하지 않는다.
5. 이상 발생과 복구 결과를 사용자에게 실시간으로 전달한다.
6. 고용량 이미지가 애플리케이션 서버의 병목이 되지 않도록 저장한다.

---

## 3. 주요 기능

### 실시간 센서 모니터링

- 온도, 습도, 수위, EC(영양 농도) 데이터 수집
- MQTT QoS 1 기반 텔레메트리 수신
- 원본 센서 로그와 식물의 최신 상태를 함께 관리
- 식물 종별 적정 범위를 기준으로 상태 표시
- Redis Pub/Sub과 SSE를 이용한 홈 화면 실시간 갱신

### 자동 환경 제어

- `AUTO` 모드에서 수위·영양 농도 이상 감지 및 자동 복구
- `MANUAL` 모드에서 사용자 중심 제어
- STM32 상태 머신 기반 펌프 제어
- 이상 발생, 제어 동작, 복구 완료 이력 저장

### 디바이스 관리

- 시리얼 번호 기반 디바이스 Claim/Unclaim
- 식물과 디바이스의 Binding/Unbinding
- 하나의 사용자가 소유한 복수 디바이스 관리
- 식물 종의 적정 환경 범위와 LED 스케줄을 디바이스에 전달
- 명령별 ACK와 타임아웃 처리

### 이미지 및 AI 분석

- 상단·측면 카메라를 이용한 식물 성장 기록
- S3 Presigned URL을 통한 디바이스 직접 업로드
- YOLO Segmentation 및 TensorRT 기반 상태 추론
- 정상, 질병, 과습, 고온·저온 스트레스 상태 분류
- 최근 14일 이미지 앨범과 성장 이력 제공

### 인증 및 알림

- Spring Security와 JWT 기반 Stateless 인증
- Access Token과 Refresh Token 분리
- Refresh Token Rotation 및 폐기 상태 관리
- Firebase Cloud Messaging 기반 이상·복구 알림
- 사용자별 Push 알림 설정

### 운영

- Docker Compose 기반 서비스 구성
- Jenkins CI/CD 및 Health Check 실패 시 이전 이미지 롤백
- Prometheus, Grafana, Loki 기반 메트릭·로그 관측
- 호스트, 컨테이너, DB, Redis, Nginx, MQTT 브로커 모니터링

---

## 4. 시스템 아키텍처

```text
┌──────────────────┐
│ React Native App │
└────────┬─────────┘
         │ HTTPS / SSE
         ▼
┌──────────────────┐       ┌───────────────┐
│      Nginx       │──────▶│  Spring Boot  │
└──────────────────┘       └───┬───┬───┬───┘
                               │   │   │
                    ┌──────────┘   │   └──────────┐
                    ▼              ▼              ▼
              ┌──────────┐   ┌──────────┐   ┌──────────┐
              │ MySQL 8  │   │ Redis 7  │   │  AWS S3  │
              │ 이력·상태 │   │ 멱등·Pub/Sub│   │ 식물 이미지│
              └──────────┘   └──────────┘   └──────────┘
                               │
                               │ MQTT
                               ▼
                        ┌──────────────┐
                        │  Mosquitto   │
                        └──────┬───────┘
                               │
                               ▼
                 ┌────────────────────────┐
                 │      Jetson Nano       │
                 │ MQTT · Camera · YOLO   │
                 └───────────┬────────────┘
                             │ UART
                             ▼
                 ┌────────────────────────┐
                 │         STM32          │
                 │ Sensor · Pump · LED    │
                 └────────────────────────┘
```

### 컴포넌트 책임

| 컴포넌트 | 책임 |
| --- | --- |
| Mobile App | 사용자 인증, 식물·디바이스 관리, 실시간 상태 및 이력 조회 |
| Spring Boot | 인증·인가, 도메인 상태 관리, MQTT 명령·텔레메트리 처리, 알림 |
| Mosquitto | 서버와 엣지 디바이스 사이의 비동기 메시지 전달 |
| Jetson Nano | MQTT 게이트웨이, 듀얼 카메라 촬영, AI 추론, STM32 중계 |
| STM32 | 센서 측정, 펌프·LED 제어, 자동 복구 상태 머신 |
| MySQL | 사용자, 식물, 센서 로그, 이벤트, 명령 결과, 알림 영속화 |
| Redis | MQTT 메시지 멱등 처리, 서버 간 SSE 이벤트 전파 |
| S3 | 식물 이미지 원본 저장 |

---

## 5. 핵심 처리 흐름

### 5.1 센서 데이터 수집과 사용자 알림

```text
1. STM32가 센서값과 상태를 측정
2. Jetson Nano가 UART 패킷을 MQTT 메시지로 변환
3. Spring Boot가 devices/{serial}/telemetry/sensors 구독
4. serial + msgId를 이용해 중복 메시지 차단
5. serial과 plantId의 활성 바인딩 검증
6. sensor_log에 원본 데이터 저장
7. plant_status에 최신 상태 반영
8. 이상 이벤트 또는 복구 이벤트 생성
9. DB 트랜잭션 커밋 후 FCM 알림 전송
10. AFTER_COMMIT 이벤트를 Redis Pub/Sub에 발행
11. 해당 사용자의 SSE 연결로 최신 홈 상태 전송
```

이 흐름에서 센서 로그, 최신 식물 상태, 이상 이벤트, 알림 데이터는 하나의 트랜잭션 안에서 처리합니다. 외부 시스템인 FCM 호출은 트랜잭션 커밋 이후 실행하여 DB 롤백과 사용자 알림이 불일치할 가능성을 줄였습니다.

### 5.2 디바이스 제어 명령과 ACK

```text
Mobile App
    │ REST 요청
    ▼
Spring Boot
    │ msgId 생성 및 ACK 대기 등록
    │ MQTT control publish
    ▼
Jetson Nano → STM32 → 실제 제어
    │
    │ telemetry/ack
    ▼
Spring Boot
    │ serial + refMsgId로 요청 매칭
    ├─ OK      → DB 상태 반영
    ├─ ERROR   → DEVICE_ACK_FAILED
    └─ 15초 초과 → DEVICE_ACK_TIMEOUT
```

MQTT 브로커의 PUBACK는 메시지가 브로커에 전달됐다는 의미이지, 물리 디바이스가 명령을 수행했다는 의미가 아닙니다. 따라서 애플리케이션 레벨 ACK를 별도로 정의했습니다.

### 5.3 이미지 업로드와 AI 추론

```text
Spring Scheduler
    │ Presigned PUT URL 발급
    │ MQTT upload-url 전송
    ▼
Jetson Nano
    │ 상단·측면 이미지 촬영
    ├─ S3에 직접 PUT
    └─ YOLO/TensorRT 추론
             │ MQTT inference telemetry
             ▼
       Spring Boot → 이미지·추론 이력 저장 → 상태·알림 갱신
```

이미지 바이너리가 Spring Boot 서버를 경유하지 않기 때문에 애플리케이션 서버의 네트워크 대역폭과 메모리 사용을 줄이고, 서버는 업로드 권한과 메타데이터만 관리합니다.

---

## 6. 백엔드 핵심 설계

### 애플리케이션 레벨 ACK

- 모든 제어 명령에 UUID 기반 `msgId` 부여
- `(serial, msgId)` 복합 키로 동시에 진행 중인 요청 구분
- `ConcurrentHashMap`으로 요청별 `CompletableFuture` 관리
- ACK 도착 시 `refMsgId`로 원 요청 완료
- 디바이스 오류와 네트워크 타임아웃을 서로 다른 API 오류로 변환
- 만료된 대기 요청을 전용 sweeper가 정리

관련 코드:

- `DeviceControlService`
- `PendingAckStore`
- `AckInboundHandler`

### MQTT 메시지 멱등성

MQTT QoS 1은 최소 한 번 전달을 보장하므로 같은 메시지가 중복 수신될 수 있습니다. 센서 및 추론 메시지의 `serial + msgId`를 Redis 키로 사용하고 `SET NX + TTL`을 적용하여 최초 메시지만 처리합니다.

### 트랜잭션 커밋 이후 부수 효과

DB 트랜잭션 안에서 FCM을 먼저 전송하면 DB가 롤백됐음에도 사용자는 성공 알림을 받을 수 있습니다. 알림 레코드와 상태 변경을 먼저 커밋하고 `afterCommit()`에서 Push를 전송하도록 분리했습니다.

### 서버 확장을 고려한 실시간 전파

SSE 연결 자체는 각 서버 인스턴스의 메모리에 존재합니다. 식물 상태 변경 이벤트는 Redis Pub/Sub 채널로 발행하여 어느 인스턴스에서 데이터가 처리되더라도 사용자 연결을 가진 인스턴스가 이벤트를 수신할 수 있도록 구성했습니다.

### 인증 토큰 재사용 방지

Refresh Token을 DB에 저장하고 재발급 시 기존 토큰을 폐기한 뒤 새 Refresh Token을 발급하는 Rotation 방식을 사용했습니다. 서명만 검증하는 JWT보다 로그아웃과 토큰 폐기 상태를 서버에서 통제할 수 있습니다.

---

## 7. 트러블슈팅

아래 내용은 현재 코드와 Git 커밋 이력으로 확인되는 변경 과정만 정리했습니다. 정량적인 성능 개선 수치는 측정하지 않았으므로 포함하지 않았습니다.

### 7.1 MQTT publish 성공과 실제 디바이스 동작 성공의 불일치

#### 문제

초기 구현은 서버가 제어 토픽에 메시지를 발행하면 API 요청을 성공으로 처리했습니다. 그러나 MQTT publish 성공은 브로커 전달 성공일 뿐, Jetson과 STM32가 실제로 Claim, Binding, Mode 변경을 수행했다는 보장이 없었습니다.

이 상태에서는 디바이스가 오프라인이거나 처리 도중 오류가 발생해도 DB만 성공 상태로 변경되어 서버와 실제 장치의 상태가 달라질 수 있었습니다.

#### 원인 분석

- MQTT 전송 계층의 성공과 비즈니스 명령 수행 성공을 동일하게 취급
- 비동기 ACK와 원본 명령을 연결할 식별자 부족
- 응답이 영원히 오지 않는 상황에 대한 타임아웃 정책 부재

#### 해결

1. 명령마다 UUID 기반 `msgId`를 생성했습니다.
2. 메시지를 발행하기 전에 `(serial, msgId)` 기준으로 ACK 대기를 등록했습니다.
3. 디바이스가 반환한 `refMsgId`로 원본 요청의 `CompletableFuture`를 완료했습니다.
4. ACK가 `OK`일 때만 DB 상태를 변경했습니다.
5. 오류 ACK는 `502 Bad Gateway`, 타임아웃은 `504 Gateway Timeout` 성격의 도메인 오류로 구분했습니다.
6. 만료된 대기 객체가 메모리에 남지 않도록 주기적으로 제거했습니다.

#### 결과와 배운 점

- API 성공의 의미를 “메시지 발행 완료”에서 “디바이스 명령 수행 확인”으로 강화했습니다.
- 네트워크 프로토콜의 전달 보장과 도메인 작업의 성공 보장은 별개라는 점을 반영했습니다.
- 정상 흐름뿐 아니라 오류 ACK, 응답 지연, 미응답을 명시적인 상태로 다루게 됐습니다.

근거 커밋: `daf5929c` — 디바이스 연결·해지·변경 로직에 ACK 대기 추가

### 7.2 식물의 디바이스 변경 과정에서 트랜잭션 충돌

#### 문제

식물 수정 API에서 기존 디바이스 연결 해제와 새 디바이스 연결을 하나의 상위 트랜잭션 안에서 처리했습니다. 이 과정에서 같은 식물과 디바이스 엔티티를 하위 로직이 다시 조회·변경하면서 영속성 컨텍스트의 오래된 상태가 새로 커밋된 값을 덮어쓰거나 DB Lock 충돌이 발생할 가능성이 있었습니다.

또한 한 단계가 실패할 경우 이미 성공한 MQTT 명령과 DB 반영 시점이 불명확해졌습니다.

#### 원인 분석

- 외부 시스템인 MQTT 응답 대기와 DB 변경이 긴 트랜잭션에 함께 포함
- 디바이스 해제와 재연결이 같은 엔티티를 반복해서 변경
- 부모 트랜잭션과 내부 처리의 영속성 컨텍스트가 동일한 범위를 공유

#### 해결

1. Claim 처리와 Binding 처리를 각각 `DeviceClaimService`, `PlantBindingService`로 분리했습니다.
2. 디바이스 단위 작업에 `REQUIRES_NEW`를 적용해 별도 트랜잭션으로 즉시 커밋했습니다.
3. 식물 생성도 `PlantCreationService`에서 먼저 커밋하여 유효한 `plantId`를 확보했습니다.
4. MQTT ACK 성공 후 해당 단계의 DB 변경을 커밋하도록 순서를 정리했습니다.
5. 상위 트랜잭션이 가진 엔티티도 변경 결과와 동기화해 오래된 값의 덮어쓰기를 방지했습니다.
6. 단계별 로그를 추가해 조회, MQTT 전송, 엔티티 변경 중 어느 구간에서 문제가 발생하는지 추적했습니다.

#### 결과와 배운 점

- 복합 작업을 식물 생성, 기존 연결 해제, 신규 연결의 독립된 단계로 분리했습니다.
- 트랜잭션을 크게 묶는 것이 항상 정합성을 높이는 것은 아니며 외부 시스템이 개입할 때는 실패 단위와 보상 전략을 함께 설계해야 한다는 점을 확인했습니다.
- 현재 방식도 DB와 MQTT를 하나의 원자적 트랜잭션으로 만들지는 못하므로, 장기적으로는 명령 상태 저장과 재조정 작업이 필요합니다.

근거 커밋: `f5763e5b` — 디바이스 변경 시 트랜잭션 분리

### 7.3 Redis Pub/Sub 메시지 역직렬화 실패로 SSE 갱신 누락

#### 문제

식물 상태 변경 이벤트를 Redis Pub/Sub으로 전달했지만, 구독 측에서 기대한 문자열과 RedisTemplate이 직렬화한 데이터 형식이 달라 메시지를 정상적으로 파싱하지 못했습니다. 그 결과 DB의 상태는 변경됐지만 앱의 SSE 화면이 갱신되지 않았습니다.

#### 원인 분석

- `RedisTemplate<String, String>` 제네릭만 지정하고 실제 Key·Value Serializer를 명시하지 않음
- 발행 측과 구독 측이 메시지 인코딩 계약을 공유하지 않음
- Redis Pub/Sub 연결 여부와 애플리케이션 메시지 파싱 성공 여부를 동일하게 판단

#### 해결

1. Redis Key와 Value Serializer를 모두 `StringRedisSerializer`로 지정했습니다.
2. Pub/Sub 메시지를 식물 ID 문자열로 통일했습니다.
3. 수신 측에서 숫자 변환 실패를 별도로 로깅하도록 했습니다.
4. DB 트랜잭션 커밋 이후에만 Redis 이벤트를 발행하도록 유지했습니다.

#### 결과와 배운 점

- Redis 연결 자체가 정상이어도 직렬화 계약이 다르면 애플리케이션 이벤트는 유실될 수 있음을 확인했습니다.
- 메시징 시스템에서는 토픽뿐 아니라 payload 형식과 serializer까지 인터페이스 계약으로 관리해야 합니다.

근거 커밋: `444fabd6` — SSE Redis 직렬화 문제 수정

### 7.4 서버 수신 시각과 실제 AI 추론 시각의 불일치

#### 문제

AI 추론 결과를 저장할 때 서버가 메시지를 처리한 현재 시각을 `inferenceAt`으로 사용했습니다. 네트워크 지연이나 재전송이 발생하면 실제 촬영·추론 시각과 DB 이력 시각이 달라져 성장 앨범과 분석 결과의 순서가 왜곡될 수 있었습니다.

#### 원인 분석

- 이벤트가 발생한 시각과 서버가 이벤트를 처리한 시각을 구분하지 않음
- 분산된 장치에서 생성된 데이터에 서버 시간을 일괄 적용

#### 해결

- MQTT payload에 포함된 측정 시각을 파싱했습니다.
- 상단 또는 측면 이미지 중 실제 존재하는 이미지의 측정 시각을 추론 발생 시각으로 저장했습니다.
- 서버 수신 시각은 별도의 운영 정보로 보고 도메인 이벤트 시각과 분리했습니다.

#### 결과와 배운 점

- 분산 시스템에서 시간은 `event time`, `ingestion time`, `processing time`으로 구분해야 합니다.
- 시계열 데이터의 정렬과 집계에는 서버 처리 시각보다 데이터 발생 시각이 중요합니다.

근거 커밋: `08321e9b` — MQTT 측정 시각을 추론 시각으로 반영

### 7.5 S3 업로드 URL과 조회 URL의 역할 혼동

#### 문제

Presigned PUT URL은 제한된 시간 동안 객체를 업로드하기 위한 URL입니다. 이를 이미지 조회 주소처럼 다루면 만료 후 `Unauthorized`가 발생하거나 DB에 장기간 저장할 수 없는 주소가 됩니다.

#### 원인 분석

- 업로드 권한 URL과 영구적으로 참조할 객체 URL의 수명·역할을 구분하지 않음
- S3 object key를 중심으로 저장 경로를 관리하지 않음

#### 해결

1. 업로드에는 만료 시간이 있는 Presigned PUT URL을 전달했습니다.
2. DB와 메시지에서는 재구성 가능한 S3 object key를 기준으로 관리했습니다.
3. 조회 주소는 bucket, region, object key로 별도 생성하도록 책임을 분리했습니다.
4. Jetson이 S3로 직접 업로드하도록 하여 서버가 이미지 바이너리를 중계하지 않게 했습니다.

#### 결과와 배운 점

- 같은 S3 URL이라도 업로드 권한과 리소스 식별자는 서로 다른 책임을 가집니다.
- 대용량 파일 처리에서는 애플리케이션 서버가 데이터 경로가 아니라 제어 경로만 담당하도록 설계하는 것이 유리합니다.

근거 커밋: `c2ad89a3` — S3 URL Unauthorized 문제 수정

---

## 8. 백엔드 지원 시 강조할 역량

### 1. 실패를 전제로 한 통신 설계

MQTT publish만으로 성공을 판단하지 않고 명령 ID, 애플리케이션 ACK, 오류 상태, 타임아웃을 설계했습니다. 물리 장치를 다루는 시스템에서 정상 흐름보다 네트워크 단절과 미응답을 먼저 고려했습니다.

### 2. 트랜잭션과 외부 시스템의 경계 설정

센서 상태 저장과 이벤트 생성은 하나의 DB 트랜잭션으로 처리하고, FCM과 같은 외부 호출은 커밋 이후 실행했습니다. MQTT와 DB처럼 하나의 트랜잭션으로 묶을 수 없는 시스템에서는 작업 단위를 분리하고 성공 순서를 명시했습니다.

### 3. 메시지 멱등성과 데이터 정합성

MQTT QoS 1의 중복 전달 가능성을 이해하고 Redis `SET NX`를 이용한 멱등 처리를 적용했습니다. 디바이스 소유권 및 활성 바인딩도 메시지 처리 전에 검증하여 잘못된 장치가 다른 식물의 데이터를 갱신하지 못하게 했습니다.

### 4. 실시간 이벤트 아키텍처

DB 변경 이벤트를 `AFTER_COMMIT`에서 발행하고 Redis Pub/Sub을 거쳐 SSE로 전달했습니다. 데이터 커밋 여부, 서버 인스턴스 간 이벤트 전달, 클라이언트 실시간 갱신의 책임을 분리했습니다.

### 5. 도메인 간 인터페이스 설계

모바일, 백엔드, Jetson, STM32가 독립적으로 개발할 수 있도록 MQTT topic, payload, `msgId/refMsgId`, ACK 상태, 오류 코드, 센서 이벤트 종류를 계약으로 정의했습니다.

### 6. 운영 가능한 서비스에 대한 관심

기능 구현에서 끝내지 않고 Docker 기반 실행 환경, Health Check, 배포 실패 시 롤백, Prometheus·Grafana·Loki 기반 모니터링을 구성했습니다.

---

## 9. 기술 선택 근거

| 선택 | 이유 | 트레이드오프 |
| --- | --- | --- |
| MQTT | 저대역폭 IoT 통신, Topic 기반 분리, QoS 지원 | 중복 전달과 별도 애플리케이션 ACK 처리 필요 |
| SSE | 서버에서 앱으로 전달하는 단방향 상태 갱신에 단순하고 적합 | 양방향 통신 불가, 재연결·다중 탭 관리 필요 |
| Redis `SET NX` | 여러 서버에서도 공유 가능한 빠른 중복 차단 | 처리 전 키가 생성되면 실패 메시지가 재처리되지 않을 수 있음 |
| Redis Pub/Sub | 서버 인스턴스 간 실시간 이벤트 전파가 간단함 | 메시지 영속성과 재처리를 보장하지 않음 |
| MySQL | 사용자·식물·이벤트 관계와 트랜잭션 처리에 적합 | 센서 로그가 대규모로 증가하면 파티셔닝·집계 전략 필요 |
| S3 Presigned URL | 이미지가 서버를 경유하지 않아 서버 부하 감소 | 만료, Content-Type, object key 보안 정책 필요 |
| JWT + Rotation | Stateless API 인증과 Refresh Token 폐기 통제 | Refresh Token 저장소 관리와 탈취 탐지 필요 |

---

## 10. 현재 한계와 후속 개선

이 저장소에 아직 적용되지 않은 내용입니다. 면접이나 자기소개서에서 완료된 성과로 표현하지 않습니다.

### 테스트

- 현재 백엔드 자동화 테스트가 없음
- JUnit 5, Testcontainers 기반 MySQL·Redis·Mosquitto 통합 테스트 필요
- ACK 성공·오류·타임아웃, MQTT 중복, 트랜잭션 롤백, 권한 검증 테스트 필요

### MQTT 멱등성

현재 Redis 멱등 키를 DB 처리 전에 등록합니다. 키 등록 후 DB 작업이 실패하면 같은 메시지가 재전송돼도 중복으로 제거될 수 있습니다.

- `(device_serial, msg_id)` DB 유니크 제약
- 처리 상태 테이블
- 실패 메시지 재처리
- Redis는 빠른 중복 차단을 위한 보조 계층으로 사용

### ACK 처리 확장성

현재 ACK 대기 저장소는 애플리케이션 인스턴스의 로컬 메모리입니다. 명령을 보낸 서버와 ACK를 소비한 서버가 다르면 매칭되지 않습니다.

- 공유 명령 상태 저장소 도입
- HTTP 요청에서 15초간 대기하지 않고 `202 Accepted + commandId` 반환
- `PENDING → ACKED/FAILED/TIMEOUT` 상태 모델
- SSE를 통한 비동기 결과 통지

### SSE 연결 안정성

- 한 사용자당 하나의 emitter만 지원
- heartbeat 및 `Last-Event-ID` 기반 복구 미구현
- 재연결 시 이전 emitter 콜백이 새 emitter를 제거할 수 있는 경쟁 조건 검토 필요

### 데이터 조회

- 디바이스 목록과 식물 상태 조회 일부에 N+1 가능성 존재
- 센서·이미지 시계열 조회를 위한 `(plant_id, measured_at)` 계열 복합 인덱스 검증 필요
- 데이터 증가 시 일 단위 집계, 파티셔닝, 보관 정책 필요

### 보안

- 운영 환경의 MQTT 익명 접속 차단 및 디바이스별 ACL 필요
- Admin, Test, Actuator endpoint 접근 정책 강화 필요
- JWT Secret 및 외부 서비스 인증 정보의 Secret 관리 필요
- 저장소에 포함된 인증 파일은 실제 사용 여부 확인 후 키 폐기·재발급 필요

### 배포

- 현재 컨테이너 교체 과정에서 짧은 다운타임 발생 가능
- Blue/Green 또는 Rolling 배포와 readiness 기반 트래픽 전환 필요
- `ddl-auto=update` 대신 Flyway와 운영 `validate` 설정 필요

---

## 11. 면접에서 설명할 수 있어야 하는 질문

1. MQTT QoS 1을 사용하면서 왜 별도의 멱등 처리가 필요한가?
2. MQTT PUBACK와 애플리케이션 ACK의 차이는 무엇인가?
3. ACK를 기다리는 요청이 많아지면 서버 스레드에 어떤 문제가 발생하는가?
4. DB 변경과 MQTT 명령을 하나의 트랜잭션으로 처리할 수 없는 이유는 무엇인가?
5. 디바이스 명령 성공 후 DB 커밋이 실패하면 어떻게 복구할 것인가?
6. WebSocket 대신 SSE를 선택한 이유는 무엇인가?
7. Redis Pub/Sub 메시지는 언제 유실될 수 있으며 어떻게 보완할 것인가?
8. 서버가 여러 대일 때 SSE와 ACK 처리는 어떻게 동작하는가?
9. 이벤트 발생 시각과 서버 수신 시각을 왜 구분해야 하는가?
10. 센서 로그가 수억 건으로 증가하면 저장과 조회 구조를 어떻게 바꿀 것인가?
11. Presigned URL이 유출되면 어떤 문제가 발생하며 어떻게 제한할 것인가?
12. FCM 전송을 트랜잭션 커밋 이후에 실행한 이유는 무엇인가?

---

## 12. 프로젝트 구조

```text
SSUKSSUK/
├── Backend/                   # Spring Boot 백엔드
│   └── src/main/java/com/ssukssuk/
│       ├── controller/        # REST, SSE 진입점
│       ├── service/           # 도메인 및 유스케이스
│       ├── domain/            # JPA Entity
│       ├── repository/        # Spring Data JPA
│       ├── infra/
│       │   ├── mqtt/          # Publisher, Subscriber, Handler, ACK
│       │   └── idempotency/   # Redis 멱등 처리
│       └── common/            # Security, Config, Exception, Response
├── Frontend/                  # React Native 앱
├── Edge/
│   └── Jetson/                # Python, MQTT, Camera, YOLO, UART
├── Embedded/
│   └── STM32/                 # STM32 펌웨어, 센서, 자동 복구
├── Infrastructure/            # Nginx, Mosquitto, Monitoring
├── Docs/                      # 프로젝트 이미지와 공개 문서
├── Jenkinsfile.ci
├── Jenkinsfile.cd
├── docker-compose.yml
└── docker-compose.monitoring.yml
```

---

## 13. 실행 방법

### 요구 사항

- Docker
- Docker Compose

### 환경변수

```bash
cp .env.example .env
```

`.env`에 MySQL, AWS, Grafana 등 실제 환경값을 입력합니다. Firebase Service Account 파일은 저장소가 아닌 서버의 별도 Secret 경로에 배치합니다.

Jetson은 `Edge/Jetson/config.example.json`과 `setting.example.json`을 각각
`config.json`, `setting.json`으로 복사한 뒤 장치·브로커 환경에 맞게 수정합니다.
AI 모델 가중치와 Firebase 설정 파일은 보안 및 용량 문제로 저장소에 포함하지 않습니다.

### 애플리케이션 실행

```bash
docker compose up -d
```

### 모니터링 실행

```bash
docker compose -f docker-compose.monitoring.yml up -d
```

---

## 14. Contributors

| 이름 | 역할 |
| --- | --- |
| 윤승혁 | 팀장 |
| 박수민 | 팀원 |
| 문하윤 | 팀원 |
| 현광수 | 팀원 |
| 사윤진 | 팀원 |
| 양다희 | 팀원 |
