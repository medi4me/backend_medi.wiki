# 5-3. 검색 성능 고도화 (Phase A)

## 배경 (문제)

사용자 여정: 카메라 촬영 → OCR → 약 이름 → 검색 → 상세 확인. 이 플로우에서 **검색 단계**가 초기에는 MFDS 공공 API 단일 소스로 구현돼 있었고, 세 가지 구조적 문제가 있었음:

### 1. 커버리지 부족

MFDS 는 국내 제조·수입 의약품 위주. 해외 약(FDA 승인 Tylenol, Advil 등) 은 매칭되지 않음. 한국 제조사가 다루지 않는 최신 약품도 누락.

### 2. 정확도 부족 (OCR 오타·표기 변형)

OCR 결과에 미세한 차이가 있으면 검색 실패:
- `타이레놀 500mg` vs `타이레놀500MG` vs `타이레놀 500 mg`
- `Tylenol` vs `TYLENOL`
- `Tyenol` (OCR 오타)

MFDS API 는 정확 매칭 경향이라 변형에 약함.

### 3. 해외 약물 미지원

여행자·해외 거주자·수입약 복용자가 사진 찍어도 빈 결과.

## 고민 (시행착오)

초기 논의에서 세 가지 방향이 후보로 나옴:

| 후보 | 해결 대상 | 비용 |
|---|---|---|
| **RAG 기반 검색** | 자연어 질의 가능 | 벡터 DB, 임베딩 비용, 응답 지연 큼 |
| **다중 소스 + 퍼지 매칭** | 커버리지 + 정확도 | Medium, 기존 구조 확장 |
| **자체 OCR 모델** | OCR 오타만 | High, GPU 인프라 + 학습 데이터 |

### RAG 를 쓰지 않은 이유

검색은 **구조화된 lookup** 문제. "타이레놀" → 정규화된 제품 레코드. RAG 는 "이 약 먹고 술 마셔도 돼?" 같은 **자연어 Q&A** 에 가치 있음. 검색에 RAG 를 적용하는 건:
- 느리고 비쌈 (임베딩 + vector similarity + LLM)
- 구조화 필드(성분/제조사/효능) 가 필요한 상세화면에 부적합
- 정답이 DB 에 있는데 LLM 을 거칠 이유 없음

→ **Chatbot 도메인에는 RAG 를 쓰되(Phase B), Search 에는 쓰지 않는다.**

### 자체 OCR 을 지금 만들지 않은 이유

- 측정 전에는 OCR 이 진짜 병목인지 불분명 (OCR 텍스트는 잘 나오는데 매칭이 실패하는 경우가 더 흔할 가능성)
- 자체 모델 운영 비용(GPU, 모델 버전관리, 드리프트 모니터링) 이 Phase A 리소스를 갉아먹음
- 결정 보류 + 교체 가능성만 확보 (`OcrPort` 추출로 전환 비용 낮춤)

### 결국 선택

**다중 소스 + 퍼지 매칭 (Phase A)** 으로 결정. 이유:
- 커버리지와 정확도 두 문제를 동시 해결
- 기존 `MedicineSearchPort` 구조 확장만으로 가능
- 즉시 실행 가능

## 결정

### (1) 다중 어댑터 병렬 호출

```
MedicineSearchService
├── MfdsMedicineSearchAdapter    (국내)
├── FdaMedicineSearchAdapter     (해외 / openFDA)
└── RxNormMedicineSearchAdapter  (이름 표준화·오타 복원)
```

- `CompletableFuture` + `searchExecutor` (6 스레드) 로 3개 어댑터 병렬 호출
- 어댑터별 2초 타임아웃
- 실패·타임아웃 격리 — 하나 죽어도 다른 결과 살아남음

### (2) 퍼지 매칭 (애플리케이션 단)

- `TextNormalizer` — 공백/괄호/용량/대소문자/특수문자 제거
- `JaroWinklerSimilarity` — OCR 오타에 강한 유사도 (공통 접두사 가산)
- 정규화 이름 기준 중복 제거 + 유사도 내림차순 정렬

### (3) 관측성 (측정 기반)

| 메트릭 | 용도 |
|---|---|
| `search.adapter.duration{adapter,outcome}` | 어댑터별 지연·성공률·타임아웃 비율 |
| `search.adapter.result_count{adapter}` | 어댑터별 결과 수 분포 |
| `search.query.total{has_results}` | 전체 쿼리 중 빈 결과 비율 |
| `search.query.sources_hit{adapter}` | 어떤 어댑터가 최종 결과에 기여했는지 |
| `ocr.extract.duration{outcome}` | OCR 지연·성공률 |
| `ocr.extract.text_length` | OCR 텍스트 길이 분포 |

상세: [[5-4. Observability 도입|Decision-04-Observability]]

### (4) OCR 추상화 (선제 리팩토링)

`OcrPort` 로 GCP Vision 호출부를 격리. 메트릭으로 측정 후 자체 OCR 전환이 정당화되면 `GoogleVisionOcrAdapter` → `FastApiOcrAdapter` 로 교체 가능한 상태.

### (5) HTTP 레벨 회귀 가드

`MedicinesSearchIntegrationTest` — 공개 엔드포인트·실패 격리·빈 결과 계약을 MockMvc 로 고정.

## 결과

### 구조적 성과

- 검색 소스 1개 → 3개, 서비스 코드는 `List<MedicineSearchPort>` 주입으로 수정 0줄
- OCR 오타 복원 경로 확보 (RxNorm approximateTerm)
- 외부 API 실패 시 HTTP 500 대신 부분 성공 (다른 어댑터 결과로 응답)
- 모든 검색/OCR 호출에 구조화 로그 + 메트릭 기록

### 수치 (현재 측정 가능한 것)

| 항목 | Phase A 이전 | Phase A 이후 |
|---|---|---|
| 검색 소스 수 | 1 (MFDS) | 3 (MFDS / FDA / RxNorm) |
| OCR 오타 복원 | 없음 | RxNorm approximateTerm 기반 |
| 실패 격리 | 없음 (HTTP 500) | 어댑터별 독립, 부분 성공 응답 |
| 관측 가능한 메트릭 | 없음 | 6종 (Prometheus 노출) |
| 테스트 커버리지 | 73건 | 121건 (+48건) |

### 수치 (트래픽 누적 후 측정 예정)

아래 지표들은 실사용 트래픽이 쌓여야 유의미:

- 어댑터별 `recall@1` (쿼리 대비 첫 결과 정확도)
- OCR `raw_length` vs 매칭 성공률 상관관계 → "OCR 이 진짜 병목인가" 판단
- 어댑터별 p50/p95/p99 지연
- 빈 결과 쿼리 비율 (`has_results=false`)

## 향후 개선 (로드맵)

### 단기

- **OCR 전환 의사결정** — 메트릭 누적 후 판단
  - OCR 실패율 > 매칭 실패율 이면 자체 OCR 정당화
  - OCR 은 멀쩡한데 매칭이 실패하면 퍼지 임계치 튜닝 또는 pg_trgm 자체 캐시 도입
- **openFDA API 키 발급** — rate limit 해제 (현재 분당 40회)
- **퍼지 매칭 임계치 튜닝** — 현재는 유사도 스코어 모두 반영, 낮은 스코어 컷오프 실험

### 중기

- **자체 약 DB + pg_trgm** — MFDS/FDA 조회 결과를 자체 Postgres 에 캐싱 + `pg_trgm` 으로 DB 레벨 퍼지 매칭. 외부 API 호출 감소.
- **FDA/RxNorm 응답 캐싱** — Redis 레이어 (동일 쿼리 반복 시 비용 절감)
- **Search → Chatbot 세션 앵커링** — 확정된 약 ID 를 챗봇 세션 context 로 전달

### 장기

- **Search 결과 랭킹 ML** — 사용자 선택 로그 기반 학습
- **Medicine 상세 정보 확장** — FDA 라벨의 `indications_and_usage`, `warnings` 등 필드 활용
