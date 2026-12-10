# UMC 9th Yeungnam Univ. Spring Boot Study

영남대학교 UMC 9기 Spring Boot 파트의 주차별 미션과 코드 리뷰 저장소입니다.
파트장으로서 스터디를 진행하고, 스터디원의 미션 코드를 PR 기반으로 리뷰했습니다.

| 항목 | 내용 |
|---|---|
| 역할 | Spring Boot 파트장 |
| 기간 | 2025.09 ~ 2025.12 |
| 진행 | 매주 1회 오프라인 스터디, 총 4명 (파트장 1명 + 스터디원 3명) |
| 학습 노트 | [Spring Boot Study Notes](https://github.com/seohyun27/umc-study-note) |

<br/>

## Curriculum

UMC 중앙 워크북을 바탕으로 매주 주제를 학습하고 미션을 수행했습니다. 주차별 요약은 학습 노트 레포에 정리했습니다.

| 주차 | 주제 | 키워드 | 노트 |
|:---:|---|---|:---:|
| 0 | 데이터베이스 설계 | ERD, 정규화 | [보기](https://github.com/seohyun27/umc-study-note/tree/main/Week00) |
| 1 | SQL 쿼리 작성 | Join, Subquery, 트랜잭션 | [보기](https://github.com/seohyun27/umc-study-note/tree/main/Week01) |
| 2 | Spring Boot 개념 | IoC, DI, Bean | [보기](https://github.com/seohyun27/umc-study-note/tree/main/Week02) |
| 3 | API 설계 및 개발 | REST API, HTTP 메서드 | [보기](https://github.com/seohyun27/umc-study-note/tree/main/Week03) |
| 4 | JPA 기초와 프로젝트 구조 | 엔티티 매핑, N+1, 계층형 · 도메인형 | [보기](https://github.com/seohyun27/umc-study-note/tree/main/Week04) |
| 5 | JPA 활용 | Spring Data JPA, 영속성 컨텍스트, JPQL | [보기](https://github.com/seohyun27/umc-study-note/tree/main/Week05) |
| 6 | QueryDSL | 동적 쿼리 | [보기](https://github.com/seohyun27/umc-study-note/tree/main/Week06) |
| 7 | 응답 통일과 예외 처리 | ApiResponse, DTO, 예외 핸들러 | [보기](https://github.com/seohyun27/umc-study-note/tree/main/Week07) |
| 8 | Swagger와 어노테이션 | Swagger, 커스텀 어노테이션 | [보기](https://github.com/seohyun27/umc-study-note/tree/main/Week08) |
| 9 | 페이징 | Page, Slice | [보기](https://github.com/seohyun27/umc-study-note/tree/main/Week09) |
| 10 | 로그인 · 회원가입 | Spring Security, Session, JWT | [보기](https://github.com/seohyun27/umc-study-note/tree/main/Week10) |

<br/>

## Code Review

### 진행 방식
1. 각자 주차별 미션을 구현해 본인 브랜치에 Push
2. `develop` 브랜치로 PR 생성
3. 파트장과 스터디원이 리뷰 후 승인 시 Merge
4. 피드백을 반영해 리팩토링

리뷰할 때는 고칠 부분만 짚기보다, 지금 구조에서 생길 수 있는 문제와 바꾸는 이유를 함께 설명하려고 했습니다.

### 리뷰 사례

#### 1. 미션과 수행 기록의 테이블 분리
미션 정보(고정 데이터)와 사용자별 수행 기록(변하는 데이터)을 한 테이블에 두려는 설계에, 중간 테이블(`UserMission`)로 나누는 방향을 제안했습니다.

![미션 테이블 설계 리뷰](./docs/images/db-design.png)

#### 2. 상황에 맞는 조회 방식
모든 조회에 Fetch Join을 쓰기보다, PK 기반 단건 조회는 기본 메서드를 유지하고 연관 엔티티를 목록으로 조회해 N+1이 생기는 지점에만 Fetch Join을 적용하도록 제안했습니다.

**단건 조회: 기본 메서드 유지**
![단건 조회 리뷰](./docs/images/jpa-n+1-1.png)

**목록 조회: N+1 지점에 Fetch Join 적용**
![목록 조회 리뷰](./docs/images/jpa-n+1-2.png)

#### 3. 불필요한 Join 제거
필터 조건인 `user_id`가 이미 Review 테이블의 FK로 있어, User 테이블과의 Join 없이 조회할 수 있다고 제안했습니다.

![Join 제거 리뷰](./docs/images/join-optimization.png)

<br/>

## Retrospective

- **스터디 운영**: 스터디원 중 한 명은 서버 개발 경험이 없었고, 한 명은 경험은 있지만 개념 이해가 부족한 상태였습니다. 계층형 구조의 데이터 흐름을 그림으로 설명하는 것부터 시작했고, 스터디가 끝난 뒤 두 사람 모두 동아리 프로젝트에 백엔드로 참여했습니다.
- **N+1 집중 학습**: N+1의 원인과 해결 방법(Fetch Join, EntityGraph 등)이 잘 정리되지 않아, 2주 동안 각자 조사한 내용을 발표하며 함께 정리했습니다.
- **리뷰에서 배운 점**: 다른 사람의 코드를 읽으며 "작성하는 코드"보다 "읽히는 코드"를 고민하게 되었습니다. 또 제가 낸 설계 제안이 오히려 비효율적인 경우도 있어, 더 나은 근거가 나오면 제안을 접는 것도 리뷰의 일부라는 것을 배웠습니다.
