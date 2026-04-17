## 💊 Mediforme 서비스 소개

건강한 복약 생활을 위한 AI 기반 다제약물 중재 관리 앱서비스, **Mediforme**!

<img width="1020" height="580" alt="메디포미 메인 표지" src="https://github.com/user-attachments/assets/e3bb3b9a-de12-4863-aa40-18a488a0cae7" />


누구나 자신의 건강 상태를 쉽게 기록하고, 복용 중인 약의 성분 충돌 여부를 AI 기반으로 실시간 분석할 수 있습니다.


## 💡 서비스 개요


| 항목 | 내용 |
|------|------|
| **서비스명** | Mediforme (메디포미) |
| **핵심 기능** | 약물 인식 / 복약 일정 관리 / 성분 충돌 경고 / 건강 상태 기록 / 챗봇 / 사용자별 통계 요약 |
| **사용 기술 스택** | Spring Boot, JPA, Spring Security, MapStruct, GCP Vision API, OpenAI API |
| **인프라** | AWS EC2, RDS, S3, VPC Subnet, NAT Instance |
| **테스트 환경** | JUnit5, Spring Boot Test, MockMvc 기반 컨트롤러 테스트 |
| **AI 기능** | Google Cloud Vision 기반 약물 OCR |
| **사용자 중심 기능** | 시각 장애인을 위한 카메라 기반 약물 탐색 및 피드백 기능 |

---

## 📖 백엔드 위키 목차

### 서비스
- [[1. 서비스 개요|Service-Overview]]
- [[2. 기술 스택|Tech-Stack]]
- [[3. 도메인 구조|Domain]]

### 아키텍처
- [[4. 아키텍처 개요|Architecture]]
- [[4-1. ERD|Architecture-ERD]]
- [[4-2. 유스케이스|Architecture-Use-Cases]]
- [[4-3. 시퀀스 다이어그램|Architecture-Sequences]]

### 기술 의사결정 (ADR)
- [[5-1. 모듈러 모놀리스 전환|Decision-01-Modular-Monolith]]
- [[5-2. 포트-어댑터 구조 도입|Decision-02-Port-Adapter]]
- [[5-3. 검색 성능 고도화 (Phase A)|Decision-03-Search-Improvement]]
- [[5-4. Observability 도입|Decision-04-Observability]]
- [[5-5. 테스트 피라미드 구축|Decision-05-Test-Pyramid]]
