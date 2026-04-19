# 4-2. 유스케이스

## 액터

| 액터 | 설명 |
|---|---|
| **일반 사용자 (User)** | 복약자 — 앱을 통해 약 등록·관리·질의 |
| **관리자 (Admin)** | 운영자 — 사용자 조회·관리 |
| **외부 시스템 (External)** | MFDS / openFDA / RxNorm / GCP Vision / OpenAI |

## 유스케이스 다이어그램

![유스케이스 다이어그램](assets-use-case-diagram.png)

> 원본 PlantUML 소스: [`assets-use-case-diagram.puml`](assets-use-case-diagram.puml) — 수정 후 재생성 방법은 하단 참조

## 유스케이스 목록

### 인증
| UC | 이름 | 액터 |
|---|---|---|
| UC-01 | 회원가입 | User |
| UC-02 | 로그인 | User |
| UC-03 | 로그아웃 | User |
| UC-04 | 토큰 재발급 | User |
| UC-05 | 비밀번호 재설정 | User |
| UC-06 | 회원 탈퇴 | User |

### 약물 인식·검색
| UC | 이름 | 액터 | 연동 |
|---|---|---|---|
| UC-10 | 카메라로 약 인식 | User | GCP Vision |
| UC-11 | 이름으로 약 검색 | User | MFDS, openFDA, RxNorm |
| UC-12 | 약 상세 정보 조회 | User | MFDS |

### 복약 관리
| UC | 이름 | 액터 |
|---|---|---|
| UC-20 | 내 약 등록 | User |
| UC-21 | 내 약 수정 | User |
| UC-22 | 내 약 삭제 | User |
| UC-23 | 알람 ON/OFF | User |
| UC-24 | 복용 체크 | User |

### 상호작용 체크
| UC | 이름 | 액터 |
|---|---|---|
| UC-30 | 신약-기존약 상호작용 확인 | User |

### 상태 일지
| UC | 이름 | 액터 |
|---|---|---|
| UC-40 | 일일 상태 기록 | User |
| UC-41 | 일일 상태 조회 | User |
| UC-42 | 주간 요약 조회 | User |
| UC-43 | 상태 수정·삭제 | User |

### 챗봇 (Phase B 예정)
| UC | 이름 | 액터 | 연동 |
|---|---|---|---|
| UC-50 | 약물 관련 자연어 질의 | User | OpenAI + 벡터 DB |

### 관리자
| UC | 이름 | 액터 |
|---|---|---|
| UC-60 | 사용자 조회 | Admin |

## 주요 관계

- UC-10 (카메라 인식) **&lt;&lt;include&gt;&gt;** UC-11 (이름 검색): 인식 후 검색으로 자동 이어짐
- UC-11 (이름 검색) **&lt;&lt;extend&gt;&gt;** UC-12 (상세 조회): 검색 결과에서 상세 이동 선택 가능
- UC-20 (내 약 등록) **&lt;&lt;include&gt;&gt;** UC-30 (상호작용 체크): 등록 시 자동 수행
- UC-50 (챗봇 질의) **&lt;&lt;extend&gt;&gt;** UC-12 (상세 조회): 상세 보다가 질문으로 이어짐

## 다이어그램 소스·재생성

소스: [`assets-use-case-diagram.puml`](assets-use-case-diagram.puml) (PlantUML)

재생성 방법:

```bash
# PlantUML 공용 서버로 렌더링
HEX=$(xxd -p assets-use-case-diagram.puml | tr -d '\n')
curl -o assets-use-case-diagram.png "http://www.plantuml.com/plantuml/png/~h${HEX}"
```

또는 로컬에 `plantuml.jar` 설치 후:

```bash
java -jar plantuml.jar assets-use-case-diagram.puml
```
