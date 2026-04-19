# 5-5. 테스트 피라미드 구축

## 배경 (문제)

초기 프로젝트의 테스트 상태:

- 컨트롤러 일부에만 간헐적 단위 테스트
- Spring context 로드 검증 없음 — 배포 후 빈 주입 오류로 터지는 일 발생
- HTTP 레벨 통합 테스트 없음 — 필터/어드바이스/응답 포맷 변경 시 수동 확인
- 리팩토링 시 **깨지는 게 무서워서 손을 못 대는 상황**

모놀리틱 → 모듈러 전환, Phase A 다중 어댑터 전환, 관측성 추가 등 굵직한 변화 전에 **안전망 확보가 선결 과제**였음.

## 고민 (시행착오)

### 테스트 전략 후보

| 전략 | 장점 | 단점 |
|---|---|---|
| (A) E2E 위주 (실 외부 API 호출) | 현실 검증 | 느림, flaky, 외부 API quota 소모 |
| (B) 단위 테스트 위주 | 빠름, 안정 | 통합 지점 (필터·어드바이스) 미검증 |
| (C) 피라미드 — 단위 + context smoke + MockMvc | 균형 | 작성 비용 분산 |

→ **(C) 테스트 피라미드** 채택.

### 각 레이어 책임 정의

```
              ▲  HTTP 통합 테스트 (MockMvc)
             ╱╲  - 필터 체인 + 컨트롤러 + 서비스 + DB (H2)
            ╱  ╲ - 외부 API 는 @MockBean
           ╱____╲
          ╱      ╲ Spring Context 스모크
         ╱        ╲ - @SpringBootTest ContextLoads 만
        ╱__________╲
       ╱            ╲ 단위 테스트
      ╱              ╲ - 도메인·유틸·서비스·어드바이스 로직
     ╱________________╲
```

### 원칙

- **피라미드 비율**: 단위 > 통합 > E2E
- **외부 의존성은 mock**: Vision·MFDS·FDA·RxNorm·Redis 는 테스트에서 절대 실제 호출하지 않음
- **H2 로 JPA 검증**: `@Transactional` 테스트 — 롤백으로 격리
- **회귀 가드 우선**: 과거 터진 이슈를 테스트로 잠금 (예: PR #29 DateTimeParseException)

## 결정

### 단위 테스트 (api 모듈)

| 영역 | 클래스 |
|---|---|
| 도메인 로직 | `InteractionEngineTest` — 순수 계산 검증 |
| 검색 유스케이스 | `MedicineSearchServiceTest` — 병합·정렬·실패 격리·메트릭 기록 |
| 검색 유틸 | `TextNormalizerTest`, `JaroWinklerSimilarityTest` |
| 검색 어댑터 | `FdaMedicineSearchAdapterTest`, `RxNormMedicineSearchAdapterTest` (클라이언트 mock) |
| 메트릭 헬퍼 | `SearchMetricsTest`, `OcrMetricsTest` (SimpleMeterRegistry) |
| OCR 서비스 | `MedicineImageRecognitionServiceImplTest` (OcrPort mock) |
| JWT | `JwtTokenProviderTest`, `JwtAuthenticationFilterTest`, `UserDetailsServiceImplTest` |
| 인증 핸들러 | `JwtAuthenticationEntryPointTest`, `JwtAccessDeniedHandlerTest` |
| 어드바이스 | `CustomRestControllerAdviceTest`, `RestControllerAdviceRegistrationTest` |

### Spring Context 스모크 (app 모듈)

- `MediformeApplicationTests` — context 가 로드되는가, 빈 주입 오류 없는가
- `ActuatorHealthSmokeTest` — `/actuator/health` 응답 확인

### MockMvc HTTP 통합 테스트 (app 모듈)

| 테스트 클래스 | 커버 범위 |
|---|---|
| `AuthEndpointIntegrationTest` | 로그인·회원가입·/users/me·탈퇴 플로우 |
| `AuthLogoutReissueIntegrationTest` | 로그아웃·재발급 + Redis 블랙리스트 |
| `ResignIntegrationTest` | 회원 탈퇴 정책 (soft delete + 토큰 무효화) |
| `StatusIntegrationTest` | Status CRUD + 날짜 파싱 회귀 가드 |
| `CheckIntegrationTest` | 상호작용 체크 ApiResponse 계약 |
| `AdminIntegrationTest` | 권한 분기 (ROLE_ADMIN vs USER) |
| `UserMedicineIntegrationTest` | 복약 체크·알람 토글 |
| `MedicinesSearchIntegrationTest` | 검색 + 실패 격리 + ApiResponse 계약 |

### 테스트 공통 인프라

- `@ActiveProfiles("test")` + `application-test.yml` — H2 + dummy env
- `@MockBean RedisConnectionFactory`, `UserTokenRedisService`, `TokenBlacklistService`
- `@MockBean ImageAnnotatorClient` (GCP Vision 호출 차단)
- `@MockBean MfdsMedicineClient`, `FdaDrugLabelClient`, `RxNormClient` (외부 API 호출 차단)
- `JwtTokenProvider` 로 테스트 유저 토큰 발급

## 결과

### 성장 경로

| 시점 | 테스트 수 | 주요 추가 |
|---|---|---|
| 초기 | ~5건 (산발적) | — |
| Context smoke 도입 | +2 | `MediformeApplicationTests` |
| Phase 1 MockMvc (Auth + /users/me) | +14 | `AuthEndpointIntegrationTest` |
| Phase 2 MockMvc (전체 도메인) | +28 | 5개 도메인 통합 테스트 |
| Phase A 단위 테스트 | +23 | 검색·OCR·메트릭·어댑터 |
| Phase A HTTP 테스트 | +8 | `MedicinesSearchIntegrationTest` |
| **현재** | **121건** | 전부 통과 |

### 회귀 가드로 잡은 사례

- **PR #29 DateTimeParseException** — `CustomRestControllerAdvice` 에서 잡히는지 통합 테스트로 고정
- **PR #37 ApiResponse 응답 포맷 통일** — JWT 401/403 응답도 `ApiResponse` 로 감싸지는지 검증
- **PR #47 어댑터 실패 격리** — MFDS 가 throw 해도 FDA 결과가 응답에 포함되는지 MockMvc 로 검증

### 리팩토링 안전망 작동

- 모놀리틱 → 모듈러 전환: 121건 통과로 동작 보존 확인
- Phase A 병렬 호출 구조 전환: 기존 서비스 테스트가 새 구조로 재작성되며 회귀 체크
- 메트릭 통합: 기존 동작 유지 + 메트릭 검증 추가

## 향후 개선

### 단기

- **JaCoCo 커버리지 리포트** — 라인/브랜치 커버리지 시각화, CI 에 게이트 추가
- **GitHub Actions CI** — PR 마다 테스트 자동 실행

### 중기

- **Testcontainers 도입** — Redis·MySQL 실 프로토콜 검증 (현재는 mock + H2)
- **Contract testing (Spring Cloud Contract)** — 프론트엔드와의 API 계약 자동 검증

### 장기

- **Mutation testing (Pitest)** — 테스트가 실제로 로직을 검증하는지 돌연변이 주입으로 확인
- **Performance test** — k6 또는 Gatling 으로 주요 엔드포인트 부하 테스트
