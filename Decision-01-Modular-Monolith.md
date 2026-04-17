# 5-1. 모듈러 모놀리스 전환

## 배경 (문제)

프로젝트 초기에는 단일 모듈 (`src/main/java/...`) Spring Boot 구조로 개발. 기능이 추가될수록 다음 문제가 드러남:

- **패키지 경계가 흐려짐** — `apiPayload.exception` 의 `CustomApiException` 을 모든 도메인이 직접 참조, 공용 코드와 도메인 코드가 같은 소스 트리에 뒤섞임
- **테스트 범위가 불분명** — 단위 테스트 한 번 돌리면 Spring context 전체가 로드됨
- **의존성 스코프 구분 불가** — Vision / JWT / MapStruct 같은 외부 라이브러리가 모두 `implementation` 으로 무차별 노출
- **확장 계획 불투명** — 챗봇·검색·상호작용 등 도메인이 커질 예정인데, 단일 모듈로는 도메인 간 경계를 강제할 수단이 없음

## 고민 (시행착오)

선택지를 다음 세 가지로 좁힘:

| 선택 | 장점 | 단점 |
|---|---|---|
| (A) 그대로 유지 + 패키지 규율 강화 | 마이그레이션 비용 0 | 규율은 언제나 깨진다. 컴파일러가 강제하지 않음 |
| (B) 멀티 모듈 Gradle (모듈러 모놀리스) | 컴파일러 레벨 경계, 스코프 구분, 점진적 분리 가능 | 빌드 복잡도 상승, 리팩토링 비용 |
| (C) 마이크로서비스 분리 | 완전한 독립성 | 인프라·운영 복잡도 폭발. 현 단계에 과함 |

(C) 는 서비스 규모 대비 과잉. (A) 는 이미 실패한 접근. (B) 로 결정.

## 결정

Gradle 멀티 모듈로 전환:

```
backend_medi/
├── common/      # 도메인 지식 없는 공용 (ApiResponse, ErrorCode, BaseEntity)
├── lib/redis/   # Redis 공용 서비스 라이브러리
├── api/         # 도메인 전체 (java-library)
└── app/         # Spring Boot 부트스트랩 (bootJar)
```

- `common` / `lib/redis` 는 도메인 무관 순수 인프라
- `api` 가 도메인 로직 집합. java-library plugin 사용, Spring Boot starter 는 `api` scope 로 전이 노출
- `app` 은 실행/통합 테스트 전용 — `bootJar` enabled, 다른 모듈은 `jar disabled`

## 결과

**구조적**
- 모듈 간 의존 방향이 컴파일러로 강제됨 (common ← lib ← api ← app)
- 외부 라이브러리 스코프를 `implementation` / `api` / `testImplementation` 으로 명확 구분
- `app` 모듈에서만 test 수행 (Spring context 필요 O), `api` 에서는 순수 단위 테스트

**도메인 경계 준비**
- `api/` 내부는 `global / user / medicine / search / check / status / chatbot / admin` 패키지로 분할
- 각 도메인 내부에서 Hexagonal (port-adapter) 패턴 적용 가능한 기반 마련

**수치**
- 빌드 타임: 단일 모듈 대비 초기 build 시 유사 (캐시 활용), incremental build 는 변경 모듈만 재빌드로 유리
- 전체 테스트 시간: 73 → 121건 성장에도 동일 수준 유지

## 향후 개선

- 도메인 크기가 더 커지면 `api/` 를 `api-user`, `api-medicine`, `api-chatbot` 등으로 추가 분리 고려
- 마이크로서비스 전환이 필요한 시점(예: 챗봇 RAG 가 GPU 서빙 필요) 에는 경계가 이미 있어 분리 비용 낮음
