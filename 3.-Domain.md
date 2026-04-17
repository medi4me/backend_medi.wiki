# 3. 도메인 구조

## 도메인 지도

```
┌────────────┐   ┌────────────┐   ┌────────────┐
│    User    │   │  Medicine  │   │   Status   │
│ (인증·프로필) │   │ (약 정보·검색) │   │ (일지·컨디션) │
└────────────┘   └────────────┘   └────────────┘
       │               │                 │
       └───────┬───────┼─────────────────┘
               │       │
         ┌─────▼───┐   │
         │ UserMed │   │
         │(복약등록) │   │
         └─────────┘   │
                       │
                 ┌─────▼─────┐
                 │   Check   │
                 │(상호작용)   │
                 └─────┬─────┘
                       │
                 ┌─────▼─────┐
                 │  Search   │
                 │(다중 소스)  │
                 └───────────┘
                       │
                 ┌─────▼─────┐
                 │  Chatbot  │
                 │ (RAG 예정) │
                 └───────────┘
```

## 도메인별 책임

### User
**역할**: 회원 가입·로그인·프로필·탈퇴·권한 관리

| 핵심 엔티티 | 설명 |
|---|---|
| `User` | 로그인 ID, 비밀번호 해시, 역할(`roleCd`), 상태(`statusCd`) |

**주요 책임:**
- JWT 발급·검증 (`JwtTokenProvider`)
- Redis 기반 블랙리스트·리프레시 토큰 저장
- 회원 탈퇴 시 `statusCd=9999` 로 soft delete + 토큰 무효화

### Medicine
**역할**: 약 데이터 관리 + 카메라 OCR

| 핵심 컴포넌트 | 설명 |
|---|---|
| `Medicine` 엔티티 | 약 마스터 데이터 |
| `MedicineImageRecognitionService` | 이미지 → 이름 후보 추출 |
| `OcrPort` | OCR 추상화 — `GoogleVisionOcrAdapter` 기본 |
| `MfdsMedicineClient` | MFDS 공공데이터 API |

### Search (포트-어댑터)
**역할**: 여러 소스에서 약 이름 검색

| 컴포넌트 | 설명 |
|---|---|
| `MedicineSearchPort` | 도메인 포트 |
| `MfdsMedicineSearchAdapter` | 국내 (MFDS) |
| `FdaMedicineSearchAdapter` | 해외 (openFDA) |
| `RxNormMedicineSearchAdapter` | 이름 표준화 (RxNorm) |
| `MedicineSearchService` | 병렬 호출·유사도 정렬·중복 제거 |
| `JaroWinklerSimilarity` | 퍼지 매칭 (OCR 오타 대응) |

상세: [[5-3. 검색 성능 고도화|Decision-03-Search-Improvement]]

### UserMedicine
**역할**: 사용자가 실제로 복용 중인 약 등록·알람·복용 체크

| 핵심 엔티티 | 설명 |
|---|---|
| `UserMedicine` | 사용자-약 연결, 요일/끼니/시간, 알람 여부 |

### Check (상호작용 체크)
**역할**: 사용자 복용약 ↔ 새 약 간 상호작용 경고

| 컴포넌트 | 설명 |
|---|---|
| `InteractionRulePort` | 상호작용 룰 조회 포트 |
| `MockInteractionRuleAdapter` | 하드코딩 규칙 (예: 타이레놀×이부프로펜) |
| `InteractionEngine` | 순수 계산 (사용자 약 + 신약 → 경고 리스트) |
| `InteractionCheckService` | 유스케이스 + 이벤트 발행 |
| `CheckCompletedEvent` | 도메인 이벤트 (느슨한 결합) |

### Status (상태 일지)
**역할**: 일일 컨디션·음주·메모 기록

| 엔티티 | 설명 |
|---|---|
| `Status` | 날짜별 1 row, 컨디션/음주/메모 |

### Chatbot
**현재**: 간단한 응답 기능만 존재.
**Phase B**: 벡터 DB + RAG 기반 근거 답변으로 확장 예정 — Search 에서 확정된 약을 세션 컨텍스트로 앵커링.

### Admin
**역할**: 관리자 권한 필요한 운영 기능 (`/admin/**` → `ROLE_ADMIN`).

## 횡단 관심사

| 영역 | 구성요소 |
|---|---|
| **공통 응답 포맷** | `ApiResponse<T>` (common 모듈) |
| **예외 처리** | `CustomApiException` + `CustomRestControllerAdvice` |
| **인증 필터** | `JwtAuthenticationFilter` + `JwtAuthenticationEntryPoint` + `JwtAccessDeniedHandler` |
| **엔티티 공통** | `BaseEntity` (createdAt / modifiedAt + Auditing) |
| **관측성** | `SearchMetrics` / `OcrMetrics` + Prometheus |

## 모듈별 도메인 배치

```
api/src/main/java/com/mediforme/mediforme/
├── global/        # 횡단 관심사 (security, advice, config)
├── user/          # User
├── medicine/      # Medicine, UserMedicine, OCR
├── search/        # Search (port-adapter)
├── check/         # Interaction check
├── status/        # Status diary
├── chatbot/       # Chatbot
└── admin/         # Admin
```
