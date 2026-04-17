# 4-1. ERD

## 전체 스키마

```mermaid
erDiagram
    USER ||--o{ USER_MEDICINE : "복용 등록"
    USER ||--o{ STATUS : "일일 상태"
    USER ||--o{ DAILY_LOG : "하루 로그"
    MEDICINE ||--o{ USER_MEDICINE : "참조"
    USER_MEDICINE ||--o{ MEDICINE_INTAKE_LOG : "복약 이력"
    STATUS ||--o{ DAILY_LOG : "상태 연결"
    COMMON_GROUP_CODE ||--o{ COMMON_CODE : "그룹"

    USER {
        Long user_id PK
        String user_login_id UK
        String user_name
        String password
        String phone
        Long role_cd "공통코드 참조"
        Long consent_cd "공통코드 참조"
        Long status_cd "공통코드 참조"
    }

    MEDICINE {
        Long medicine_id PK
        String medicine_name
        Text description
        Text medicine_benefit
        String medicine_component
        Text drug_interaction
        Integer medicine_amount
        String image_url
    }

    USER_MEDICINE {
        Long user_medicine_id PK
        Long user_id FK
        Long medicine_id FK
        String dosage
        Long meal_cd
        Long time_cd
        Long days_of_week_cd
        Boolean is_alarm
    }

    MEDICINE_INTAKE_LOG {
        Long intake_id PK
        Long user_medicine_id FK
        LocalDate intake_date
        LocalTime intake_time
        Boolean is_taken
    }

    STATUS {
        Long status_id PK
        Long user_id FK
        LocalDate status_date
        Long default_status_cd
        Long drink_cd
        Long condition_cd
        Text status_memo
    }

    DAILY_LOG {
        Long daily_log_id PK
        Long user_id FK
        Long status_id FK
        LocalDate log_date "UNIQUE(user_id, log_date)"
    }

    COMMON_GROUP_CODE {
        String com_code_group_id PK
        String com_code_group_name
    }

    COMMON_CODE {
        Long com_code_id PK
        String com_code_group_cd FK
        String com_code_cd
        String com_code_name
        Integer sort_order
        Boolean usage_yn
        String attribute1
        String attribute2
        String attribute3
    }
```

## 공통 베이스 필드

모든 엔티티는 `BaseEntity` 상속:

| 필드 | 용도 |
|---|---|
| `created_at` | 생성 시각 (JPA Auditing) |
| `modified_at` | 수정 시각 |
| `creator_id` | 생성자 ID |
| `modifier_id` | 수정자 ID |

## 주요 관계

| 관계 | 설명 |
|---|---|
| `User` 1 — N `UserMedicine` | 한 사용자가 여러 약 등록 |
| `Medicine` 1 — N `UserMedicine` | 같은 약을 여러 사용자가 등록 |
| `UserMedicine` 1 — N `MedicineIntakeLog` | 등록약 하나당 여러 복약 이력 |
| `User` 1 — N `Status` | 일일 상태 기록 |
| `User` 1 — N `DailyLog` + UNIQUE(user_id, log_date) | 하루 1 row 보장 |
| `Status` 1 — N `DailyLog` | 하루에 하나의 status 연결 |

## 공통 코드 (Soft FK)

`role_cd`, `meal_cd`, `time_cd` 등은 **JPA 관계 매핑 없이** `Long` 으로 저장하고, `CommonCode` 테이블에서 `com_code_cd` 값으로 조회하는 **소프트 참조** 구조.

이유:
- JOIN 이 필요한 케이스가 드물고 코드 값 자체가 의미를 가짐 (예: `statusCd=9999` → 탈퇴)
- 연관 관계가 많아지면 `User` 엔티티가 비대해짐
- 공통 코드는 캐싱 가능성이 있어 N+1 회피 목적도 있음

## 인덱스

현재 명시적 인덱스는 `UNIQUE` 제약만:

- `t_user.user_login_id` — UNIQUE
- `t_daily_log(user_id, log_date)` — UNIQUE

향후 조회 빈도·쿼리 패턴 확보 후 추가 예정 (예: `t_user_medicine.user_id`).
