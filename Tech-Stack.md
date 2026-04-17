# 2. 기술 스택

## 코어

| 항목 | 버전/비고 |
|---|---|
| Java | 17 |
| Spring Boot | 3.3.2 |
| Gradle | 8.8 (멀티 모듈) |
| JPA / Hibernate | Spring Data JPA 3.3 |
| Spring Security | 6.3 |

## 데이터

| 항목 | 용도 |
|---|---|
| MySQL 8 | 메인 RDB |
| H2 | 테스트 (in-memory) |
| Redis | JWT 블랙리스트, Refresh token |

## 외부 API

| 항목 | 용도 |
|---|---|
| GCP Cloud Vision | OCR |
| MFDS 공공데이터 | 국내 의약품 |
| openFDA | 해외 의약품 |
| NIH RxNorm | 이름 표준화·퍼지 매칭 |
| OpenAI | 챗봇 (Phase B 예정) |
| CoolSMS | 문자 인증 |

HTTP 클라이언트: Spring `RestClient` (FDA/RxNorm), `HttpURLConnection` (MFDS 레거시).

## 주요 라이브러리

- **JJWT** — JWT 발급·검증
- **MapStruct + Lombok** — DTO 매핑
- **Jakarta Validation** — 입력 검증
- **Micrometer + Prometheus Registry** — 메트릭

## 테스트

JUnit 5 · Mockito · AssertJ · Spring Boot Test · MockMvc · `SimpleMeterRegistry`.

## 인프라

AWS EC2 / RDS / S3 / VPC·NAT. Prometheus + Grafana 예정.

## 모듈 구조

```
backend_medi/
├── common/    # ApiResponse, ErrorCode, BaseEntity
├── lib/redis/ # Redis 공용
├── api/       # 도메인 (java-library)
└── app/       # 부트스트랩 (bootJar)
```

상세 근거: [[5-1. 모듈러 모놀리스 전환|Decision-01-Modular-Monolith]]
