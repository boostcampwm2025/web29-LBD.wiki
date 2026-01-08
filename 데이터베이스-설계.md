# V1 (프로토타입)
<img width="1000" height="443" alt="image" src="https://github.com/user-attachments/assets/5fc16920-a4b6-44bf-b87f-425e566391c5" />

## 테이블 상세 설명
### 1.user (사용자)
학습 플랫폼의 사용자 정보를 저장합니다.
| 컬럼명 | 타입 | 제약조건 | 설명 |
|---|---|---|---|
| id | INT | PK, AUTO_INCREMENT | 사용자 고유 식별자 |
| email | VARCHAR(255) | UNIQUE, NOT NULL | 사용자 이메일 (로그인 ID) |
| created_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | 계정 생성 일시 |
| updated_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | 정보 수정 일시 |

* 이메일을 사용자 식별자로 사용 (UNIQUE 제약)
* 타임스탬프 자동 관리

⠀
### 2.solution (문제 정답)
문제 해결을 위한 설정 정보를 저장합니다.
| 컬럼명 | 타입 | 제약조건 | 설명 |
|---|---|---|---|
| id | INT | PK, AUTO_INCREMENT | 해결책 고유 식별자 |
| config_type | VARCHAR(255) |  | 설정 타입 (예: docker, terraform) |
| config_info | JSON |  | 설정 상세 정보 (JSON 형식) |

* JSON 타입으로 유연한 설정 구조 지원
* 문제별로 다양한 형태의 해결책 제공 가능

⠀
### 3.problem (문제)
학습할 문제 정보를 저장합니다.
| 컬럼명 | 타입 | 제약조건 | 설명 |
|---|---|---|---|
| id | INT | PK, AUTO_INCREMENT | 문제 고유 식별자 |
| solution_id | INT | FK → solution(id) | 연결된 해결책 ID |
| type | ENUM | 'sinario', 'unit', 'cheatsheet' | 문제 타입 |
| title | VARCHAR(255) |  | 문제 제목 |
| description | TEXT | NOT NULL | 문제 설명 |
| created_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | 문제 생성 일시 |
| updated_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | 문제 수정 일시 |

* 3가지 문제 타입 지원: 시나리오형, 단위형, 치트시트(쿡북)형
* Solution과 Many-to-One 관계

⠀
### 4.cheatsheet (문제집)
여러 문제를 묶은 문제집 정보를 저장합니다.
| 컬럼명 | 타입 | 제약조건 | 설명 |
|---|---|---|---|
| id | INT | PK, AUTO_INCREMENT | 문제집 고유 식별자 |
| title | VARCHAR(255) |  | 문제집 제목 |
| description | TEXT |  | 문제집 설명 |

* 학습 경로나 커리큘럼 구성에 활용
* Problem과 Many-to-Many 관계 (중간 테이블 through)

⠀
### 5.cheatsheet_problem (문제집-문제 연결)
문제집과 문제 간의 다대다 관계를 관리하는 중간 테이블입니다.
| 컬럼명 | 타입 | 제약조건 | 설명 |
|---|---|---|---|
| cheatsheet_id | INT | PK, FK → cheatsheet(id) | 문제집 ID |
| problem_id | INT | PK, FK → problem(id) | 문제 ID |
| problem_number | INT |  | 문제집 내 문제 순서 |

* 복합 Primary Key (cheatsheet_id, problem_id)
* problem_number로 문제 순서 관리 가능
* 하나의 문제가 여러 문제집에 포함 가능

⠀
### 6.related_problem (연관 문제)
문제 간의 연관 관계를 관리하는 자기 참조 테이블입니다.
| 컬럼명 | 타입 | 제약조건 | 설명 |
|---|---|---|---|
| problem_id | INT | PK, FK → problem(id) | 기준 문제 ID |
| related_problem_id | INT | PK, FK → problem(id) | 연관 문제 ID |

* 복합 Primary Key (problem_id, related_problem_id)
* Problem 자기 참조 Many-to-Many 관계
* "이 문제를 풀기 전에 저 문제를 먼저 풀어보세요" 같은 학습 경로 제시

⠀
## 테이블 관계 (Relationships)
### 1. Problem ↔ Solution (Many-to-One)

problem.solution_id → solution.id
* 하나의 문제는 하나의 해결책을 가짐
* 하나의 해결책은 여러 문제에서 사용 가능

### 2. Cheatsheet ↔ Problem (Many-to-Many)

cheatsheet ← cheatsheet_problem → problem
* 하나의 문제집은 여러 문제를 포함
* 하나의 문제는 여러 문제집에 포함 가능
* problem_number로 문제 순서 지정

### 3. Problem ↔ Problem (Many-to-Many, Self-referencing)

problem ← related_problem → problem
* 문제 간 연관 관계 표현
* 선수 학습 문제, 유사 문제 등 추천 가능

---

# V2