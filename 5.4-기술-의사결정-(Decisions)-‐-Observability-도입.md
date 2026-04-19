# 5-4. Observability 도입

## 배경 (문제)

Phase A 로 검색 파이프라인을 다중 어댑터 구조로 전환했지만, 다음 질문에 답할 수단이 없었음:

- **어떤 어댑터가 실제로 결과에 기여하는가** (MFDS 비중 vs FDA 비중)
- **OCR 텍스트는 잘 나오는데 매칭이 실패하는 것인가, OCR 자체가 실패하는 것인가**
- **어댑터별 지연이 2초 타임아웃에 근접하는가**
- **사용자 쿼리 중 빈 결과로 끝나는 비율은 얼마인가**
- **Vision OCR 을 자체 OCR 로 교체할 만한 근거가 있는가**

"감" 으로 답하지 않으려면 측정 인프라가 먼저 필요.

## 고민 (시행착오)

측정 도구 선택:

| 후보 | 장점 | 단점 |
|---|---|---|
| **Spring Boot Actuator + Micrometer** | Spring 에코시스템 표준, Prometheus 호환 | Grafana 대시보드 별도 |
| **APM (Datadog / NewRelic)** | 완제품, 자동 계측 | 비용, 데이터 외부 반출 |
| **로그 기반 분석** | 구현 간단 | 집계·쿼리 어려움 |

→ **Actuator + Micrometer + Prometheus** 선택. 이유:
- Spring Boot 3.3 에 기본 포함
- 메트릭은 Prometheus 로 수집, 나중에 Grafana 연결
- 로그는 구조화 필드로 보완 (grep/jq 가능)

**측정 대상 설계 원칙**:
- **행위 단위**가 아니라 **결정 단위**로 태깅 (성공 vs 실패 vs 타임아웃을 구분해야 의미 있음)
- PII 안 남기기 — 약 이름은 로깅해도 되지만 개인 식별 불가
- 테스트로 메트릭 기록 검증 (`SimpleMeterRegistry`)

## 결정

### 메트릭 헬퍼 추출

도메인 서비스에 Micrometer 코드를 흩뿌리지 않고 헬퍼 클래스로 응집:

- `SearchMetrics` — 검색 파이프라인 메트릭
- `OcrMetrics` — OCR 파이프라인 메트릭
- outcome 은 `Outcome` enum 으로 캡슐화 (태그 오타 방지)

### 메트릭 목록

| 이름 | 유형 | 태그 | 의미 |
|---|---|---|---|
| `search.adapter.duration` | Timer | `adapter`, `outcome`(success/failure/timeout) | 어댑터별 지연·결과 분포 |
| `search.adapter.result_count` | DistributionSummary | `adapter` | 어댑터가 리턴한 결과 수 |
| `search.query.total` | Counter | `has_results`(true/false) | 전체 쿼리 vs 빈 결과 |
| `search.query.sources_hit` | Counter | `adapter` | 실제 결과 기여한 어댑터 |
| `ocr.extract.duration` | Timer | `outcome`(success/empty/failure) | OCR 지연·결과 분포 |
| `ocr.extract.text_length` | DistributionSummary | — | OCR 결과 텍스트 길이 |

모두 `/actuator/prometheus` 로 자동 노출.

### 구조화 로깅

- 검색 진입: `log.info("search query name='{}' normalized='{}'", name, normalized)`
- 어댑터별 성공: `log.debug("adapter MFDS success count=5 duration=120ms")`
- 어댑터별 실패/타임아웃: `log.warn("adapter FDA timeout duration=2001ms")`
- 최종 결과: `log.info("search done count=7 adapters_hit=[MFDS, FDA]")`
- OCR 성공: `log.info("ocr result raw_length=42 candidates=3 outcome=success duration=800ms")`

### 테스트

`SimpleMeterRegistry` 로 메트릭 기록 검증:

```java
assertThat(registry.find("search.adapter.duration")
    .tag("adapter", "MFDS").tag("outcome", "success").timer().count())
    .isEqualTo(1);
```

단위 테스트에서 각 outcome 분기가 기록되는지 확인.

### 아키텍처 영향

검색 서비스가 `SearchMetrics` 를 주입받고, `callAdapter(port)` 헬퍼에서 시작/종료 시각 측정 + `TimeoutException` 체인 검사로 FAILURE vs TIMEOUT 구분:

```java
.orTimeout(TIMEOUT_MS, TimeUnit.MILLISECONDS)
.exceptionally(ex -> {
    Outcome outcome = isTimeout(ex) ? TIMEOUT : FAILURE;
    metrics.recordAdapterCall(adapterName, duration, outcome, 0);
    // ...
});
```

## 결과

### 운영

- `/actuator/prometheus` 에서 Prometheus 형식으로 실시간 노출
- `/actuator/health` 퍼블릭, Redis 헬스체크는 test 프로파일에서만 비활성

### 기대 효과 (트래픽 누적 후)

| 질문 | 사용할 메트릭 |
|---|---|
| MFDS vs FDA 기여 비중? | `search.query.sources_hit{adapter=...}` |
| 어떤 어댑터가 가장 빠른가? | `search.adapter.duration` histogram |
| 2초 타임아웃 hit 율? | `search.adapter.duration{outcome=timeout}` |
| 빈 결과 쿼리 비율? | `search.query.total{has_results=false}` / total |
| OCR 이 병목인가? | `ocr.extract.duration` 분포 + `ocr.extract.text_length` 분포 |
| OCR 실패율? | `ocr.extract.duration{outcome=failure}` |

### 테스트 커버리지

- `SearchMetricsTest` — 4건 (어댑터 호출 기록, outcome 태그, 쿼리 총계, 소스 히트)
- `OcrMetricsTest` — 3건 (추출 기록, outcome 태그, 음수 길이 스킵)
- `MedicineSearchServiceTest` — 메트릭 기록 검증 4건 추가
- `MedicineImageRecognitionServiceImplTest` — OCR 메트릭 검증 6건

## 향후 개선

### 단기

- **Grafana 대시보드** — 트래픽 누적 후. 검색 어댑터별 p95 지연·실패율·소스 히트 분포 패널 구성
- **알람 규칙** — 어댑터별 `timeout` 비율이 임계치 이상 지속될 때 경고
- **build-info** — `/actuator/info` 에 빌드 시각·Git commit 노출 (배포 추적)

### 중기

- **SLI/SLO 정의**
  - SLI: 검색 성공률 (`has_results=true` / total)
  - SLO: 월간 95% 이상
- **Custom 메트릭 추가** — 상호작용 체크 지연, JWT 발급·검증 지연

### 장기

- **Distributed tracing** — OpenTelemetry 도입. 카메라 → OCR → 검색 플로우를 하나의 trace 로 상관 추적 가능
