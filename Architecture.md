# 4. 아키텍처 개요

## 레이어 구조

```mermaid
flowchart TB
    Client[Client App]

    subgraph Filter["Security Filter Chain"]
        JWT[JwtAuthenticationFilter]
        EP[EntryPoint / AccessDeniedHandler]
    end

    subgraph Controller["Presentation"]
        REST[REST Controllers]
    end

    subgraph Application["Application Layer"]
        SVC[Services / UseCases]
        EVT[Domain Events]
    end

    subgraph Domain["Domain Layer"]
        PORT[Ports]
        ENG[Engines / Pure Logic]
    end

    subgraph Adapter["Adapter Layer"]
        ADP_DB[Repositories]
        ADP_EXT[External Clients]
        ADP_OCR[OCR Adapter]
    end

    subgraph External["External Systems"]
        DB[(MySQL)]
        REDIS[(Redis)]
        MFDS[MFDS API]
        FDA[openFDA]
        RXN[RxNorm]
        VISION[GCP Vision]
    end

    Client --> Filter --> Controller
    Controller --> Application
    Application --> Domain
    Application --> Adapter
    ADP_DB --> DB
    ADP_EXT --> MFDS & FDA & RXN
    ADP_OCR --> VISION
    Application --> REDIS
```

## 모듈 배치

```
backend_medi/
├── common/        # 공용 응답·예외·BaseEntity
├── lib/redis/     # Redis 공용 서비스
├── api/           # 도메인 코드 (java-library)
│   └── src/main/java/com/mediforme/mediforme/
│       ├── global/   # 횡단 관심사
│       ├── user/     # 인증·프로필
│       ├── medicine/ # 약·OCR
│       ├── search/   # 검색 (port-adapter)
│       ├── check/    # 상호작용 체크
│       ├── status/   # 일지
│       ├── chatbot/  # 챗봇
│       └── admin/    # 관리자
└── app/           # Spring Boot bootJar + 통합 테스트
```

각 모듈의 의존성 방향:
```
common ← lib/redis ← api ← app
```

`common` / `lib/redis` 는 도메인 지식 0, 순수 인프라 유틸.
`api` 가 실제 도메인 계층 — 외부 노출용 API scope 로 Spring Boot starter·common·lib:redis 를 전이.
`app` 는 부트스트랩·테스트 전용.

## 요청 처리 흐름

1. **Client → Filter**: `JwtAuthenticationFilter` 가 Bearer 토큰 검증. 공개 엔드포인트(`/auth/**`, `/medicines/**`, `/actuator/**` 등) 는 제외.
2. **Filter → Controller**: Spring MVC 라우팅.
3. **Controller → Service**: 요청 DTO 검증(`@Valid`) 후 유스케이스 호출.
4. **Service → Domain**: 포트·엔진·이벤트로 비즈니스 로직 수행.
5. **Service → Adapter**: Repository / 외부 API 호출.
6. **Response**: `ApiResponse<T>` 로 래핑 → JSON.

## 포트-어댑터 적용 지점

| 포트 | 어댑터 |
|---|---|
| `OcrPort` | `GoogleVisionOcrAdapter` |
| `MedicineSearchPort` | `MfdsMedicineSearchAdapter`, `FdaMedicineSearchAdapter`, `RxNormMedicineSearchAdapter` |
| `InteractionRulePort` | `MockInteractionRuleAdapter` |

외부 교체 가능성 있는 지점만 포트화 — 모든 의존성을 포트로 뽑지는 않음.

## 병렬 처리 (검색)

`MedicineSearchService` 는 여러 `MedicineSearchPort` 를 `CompletableFuture` + `searchExecutor` (6 스레드) 로 병렬 호출.
어댑터별 2s 타임아웃 → `exceptionally` 에서 FAILURE/TIMEOUT 메트릭 기록 후 빈 리스트 대체.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as MedicineSearchService
    participant MFDS
    participant FDA
    participant RXN as RxNorm

    C->>S: searchByName("tylenol")
    par 병렬 호출
        S->>MFDS: searchByName
        S->>FDA: searchByName
        S->>RXN: searchByName
    end
    MFDS-->>S: [타이레놀, ...]
    FDA-->>S: [TYLENOL, ...]
    RXN-->>S: [TYLENOL, ...]
    S->>S: 정규화·중복 제거·유사도 정렬
    S-->>C: ApiResponse<List>
```

## 관측성 통합

- `/actuator/health`, `/actuator/prometheus` 공개
- 검색 메트릭: `search.adapter.duration`, `search.query.*`
- OCR 메트릭: `ocr.extract.duration`, `ocr.extract.text_length`

상세: [[5-4. Observability 도입|Decision-04-Observability]]

## 관련 페이지

- [[4-1. ERD|Architecture-ERD]]
- [[4-2. 유스케이스|Architecture-Use-Cases]]
- [[4-3. 시퀀스 다이어그램|Architecture-Sequences]]
