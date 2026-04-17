# 5-2. 포트-어댑터 구조 도입

## 배경 (문제)

초기 코드에서 도메인 서비스가 외부 의존성을 **직접 참조**하고 있었음:

```java
// 초기 MedicineSearchService
public class MedicineSearchService {
    private final MfdsMedicineClient mfdsClient; // 구체 클래스 직접 의존

    public List<...> search(String name) {
        JSONArray items = mfdsClient.fetchItemsByName(name);
        // ... MFDS 응답 파싱 로직이 서비스 안에
    }
}
```

비슷하게 OCR 도 `ImageAnnotatorClient` 를 서비스가 직접 받고, 상호작용 체크도 하드코딩된 if-else 룰이 서비스에 박혀 있었음.

**문제점:**
- 외부 API 바꾸거나 추가할 때 서비스 수정 필수 → 변경 파급 큼
- 단위 테스트 시 Vision/MFDS 같은 외부 의존을 mocking 하기 까다로움
- 도메인 로직과 인프라 로직이 한 클래스에 섞임

## 고민 (시행착오)

선택지:

| 선택 | 장점 | 단점 |
|---|---|---|
| (A) 모든 외부 의존을 인터페이스화 | 완전한 추상화 | 과잉 설계. 트리비얼한 repo 까지 인터페이스화는 비용만 |
| (B) **변경 가능성 높은 지점만 포트화** | 실제 가치 있는 곳에 집중 | 판단 기준 필요 |
| (C) 그냥 두고 변경 시점에 대응 | 비용 최소 | "변경 시점" 이 오면 이미 늦음 |

(B) 로 결정. 포트로 뽑을 기준:
- **외부 교체 가능성** (다른 공급자로 바꿀 수 있는가)
- **Mock/테스트 필요성** (유닛 테스트에서 대체 필요한가)
- **도메인 핵심 vs 인프라** (도메인 안에서 "무엇" 이고 "어떻게" 는 밖인가)

## 결정

3개 지점에 포트 도입:

| 포트 | 어댑터 (현재) | 교체 가능성 |
|---|---|---|
| `OcrPort` | `GoogleVisionOcrAdapter` | FastAPI 자체 OCR 모델로 교체 가능성 (측정 후 판단) |
| `MedicineSearchPort` | `MfdsMedicineSearchAdapter`, `FdaMedicineSearchAdapter`, `RxNormMedicineSearchAdapter` | 해외 소스 추가·교체 상시 발생 |
| `InteractionRulePort` | `MockInteractionRuleAdapter` | Mock → 실제 상호작용 DB·API 로 교체 예정 |

### 구조

```
api/src/main/java/com/mediforme/mediforme/
├── medicine/
│   ├── external/
│   │   ├── port/OcrPort.java              # 도메인 포트
│   │   └── adapter/GoogleVisionOcrAdapter.java
│   └── service/impl/MedicineImageRecognitionServiceImpl.java  # OcrPort 의존
├── search/
│   ├── port/MedicineSearchPort.java
│   └── adapter/
│       ├── MfdsMedicineSearchAdapter.java
│       ├── FdaMedicineSearchAdapter.java
│       └── RxNormMedicineSearchAdapter.java
└── check/
    ├── port/InteractionRulePort.java
    └── adapter/MockInteractionRuleAdapter.java
```

### 포트로 뽑지 않은 것들

- `UserRepository` / `UserMedicineRepository` 같은 JPA repository — Spring Data 가 이미 추상화
- JWT 발급·검증 (`JwtTokenProvider`) — 한 구현으로 충분, 교체 가능성 낮음
- MapStruct 매퍼 — 순수 변환 로직, 테스트 시 대체 필요 없음

## 결과

**Phase A 에서 효과 검증**

`MedicineSearchService` 가 `List<MedicineSearchPort>` 를 주입받는 구조로, FDA/RxNorm 어댑터 추가 시 **서비스 수정 0줄**:

```java
@Service
public class MedicineSearchService {
    private final List<MedicineSearchPort> ports;  // Spring 이 @Component 모두 수집
    // ...
}
```

- MFDS 전용 → 3개 어댑터 병렬 호출 전환, 서비스 로직은 `List<Port>` 순회로 그대로
- 테스트에서 `@Mock MedicineSearchPort portA, portB` 로 다중 어댑터 시나리오 단위 검증 가능

**OcrPort**

현재는 GCP Vision 단일 어댑터뿐이지만, 메트릭 기반으로 자체 OCR 도입을 판단할 수 있게 전환 비용을 낮춤. 상세: [[5-3. 검색 성능 고도화|Decision-03-Search-Improvement]] 의 "OCR 전환 판단" 섹션 참고.

**InteractionRulePort**

Mock 어댑터가 하드코딩 규칙을 제공하지만, 실제 상호작용 DB 연동 시 어댑터만 교체하면 됨. 서비스·엔진 로직은 안정.

## 향후 개선

- **Phase B (챗봇 RAG)**: `VectorSearchPort` / `EmbeddingPort` 로 동일 패턴 확장 예정
- **Result 도메인**: Search→Check→Result 파이프라인에서 Result 생성 지점도 포트화 고려
- **성능 메트릭 기반 OCR 전환 의사결정**: Phase A 관측성으로 OCR 자체 구현 전환 여부 데이터 기반 판단
