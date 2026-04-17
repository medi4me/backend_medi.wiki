# 4-3. 시퀀스 다이어그램


## 카메라 → OCR → 검색

```mermaid
sequenceDiagram
    participant C as Client
    participant MC as MedicineController
    participant MR as MedicineImageRecognitionService
    participant OP as OcrPort
    participant GV as GCP Vision
    participant SC as SearchController
    participant SS as MedicineSearchService
    participant MFDS
    participant FDA
    participant RXN as RxNorm

    Note over C,GV: Step 1 — 이미지 OCR
    C->>MC: POST /v2/medicines/camera (image)
    MC->>MR: recognizeMedicineCandidates
    MR->>OP: extractText(bytes)
    OP->>GV: batchAnnotateImages (TEXT_DETECTION)
    GV-->>OP: raw text
    OP-->>MR: fullText
    MR->>MR: 정규화·후보 추출·스코어링
    MR-->>MC: candidates
    MC-->>C: ApiResponse<List<String>>

    Note over C,RXN: Step 2 — 약 검색
    C->>SC: GET /medicines?name={topCandidate}
    SC->>SS: searchByName
    par 병렬 호출
        SS->>MFDS: fetchItemsByName
        SS->>FDA: fetchOpenFdaByName
        SS->>RXN: fetchApproximateCandidates
    end
    MFDS-->>SS: [items]
    FDA-->>SS: [openfda]
    RXN-->>SS: [candidates]
    SS->>SS: 병합·유사도 정렬·중복 제거
    SS-->>SC: List<MedicineSearchItemDto>
    SC-->>C: ApiResponse
```

상세: [[5-3. 검색 성능 고도화|Decision-03-Search-Improvement]]

---

## 상호작용 체크 + 도메인 이벤트

```mermaid
sequenceDiagram
    participant C as Client
    participant IC as InteractionController
    participant ICS as InteractionCheckService
    participant UMR as UserMedicineRepository
    participant IRP as InteractionRulePort
    participant MIA as MockInteractionRuleAdapter
    participant IE as InteractionEngine
    participant EP as EventPublisher
    participant L as EventListener (미래)

    C->>IC: POST /v2/medicine-interactions/check (userId, newMed)
    IC->>ICS: check(userId, newMed)
    ICS->>UMR: findByUserId
    UMR-->>ICS: List<UserMedicine>
    ICS->>IRP: lookupByMedicineName(newMed)
    IRP->>MIA: 룰 조회
    MIA-->>IRP: 상호작용 규칙
    IRP-->>ICS: warnings 매핑 자료
    ICS->>IE: evaluate(userMeds, newMed)
    IE-->>ICS: List<Warning>
    ICS->>EP: publishEvent(CheckCompletedEvent)
    EP-->>L: 이벤트 비동기 전달 (로깅·히스토리·알림 등)
    ICS-->>IC: List<Warning>
    IC-->>C: ApiResponse<List>
```

**설계 포인트**:
- `InteractionEngine` 은 순수 계산 (I/O 없음) — 테스트하기 쉬움
- `InteractionRulePort` 추상화 — `MockInteractionRuleAdapter` → 실 API 어댑터로 교체 가능
- `CheckCompletedEvent` — 향후 이력 저장·알림 발송 리스너 추가 시 서비스 코드 수정 없이 확장

상세: [[5-2. 포트-어댑터 구조 도입|Decision-02-Port-Adapter]]

---

## 공통 패턴

| 요소 | 적용 지점 |
|---|---|
| **응답 래핑** | 모든 컨트롤러 → `ApiResponse<T>` |
| **예외 처리** | `CustomRestControllerAdvice` 가 도메인 예외 → ErrorCode 매핑 |
| **인증** | `JwtAuthenticationFilter` → 컨트롤러 (공개 엔드포인트 제외) |
| **관측성** | 검색·OCR 서비스 → Micrometer 메트릭 기록 |
