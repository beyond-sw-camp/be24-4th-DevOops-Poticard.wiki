# 🏢 Company & Application System Specification

본 문서는 Poticard 플랫폼의 핵심 비즈니스 로직인 기업 공고 관리, 구직자 지원 프로세스, 그리고 사용자 맞춤형 공고 추천 시스템에 대한 상세 명세를 다룹니다.

---

## 1. 공고 관리 시스템 (Recruitment Management)

### **1.1 공고 라이프사이클 및 상태 제어**
* **상태 구분**: 공고는 `RECRUITING`(모집 중)과 `CLOSED`(종료) 두 가지 상태로 관리됩니다.
* **노출 제어**: `publicOpen` 설정에 따라 기업 담당자가 공고의 외부 노출 여부를 실시간으로 전환할 수 있습니다.
* **지원자 통계**: 
    * `applicants`: 해당 공고의 누적 지원자 수입니다.
    * `newApplicants`: 기업 담당자가 확인하지 않은 신규 지원자 수로, 지원 발생 시 자동으로 증가하며 담당자 확인 시 초기화됩니다.

### **1.2 조회수 및 데이터 갱신**
* 상세 조회 시 `increaseViewCount()`가 실행되어 조회수가 1씩 증가합니다.
* 데이터 수정 시에는 `RegReq` DTO를 통해 전달된 스킬셋을 `,` 기준으로 정규화(`normalizeSkills`)하여 중복을 제거하고 문자열로 저장합니다.

---

## 2. 지원 및 관심 등록 (Apply & Favorite)

### **2.1 비관적 락(Pessimistic Lock)을 활용한 동시성 제어**
지원자 수나 관심 등록 수와 같은 카운팅 데이터는 여러 사용자가 동시에 조작할 때 데이터 정합성 문제가 발생할 수 있습니다. 이를 방지하기 위해 다음 로직을 적용했습니다.
* **적용**: `CompanyRepository.findByIdWithLock`
* **설명**: 지원하기(`apply`) 또는 관심 등록(`toggleFavorite`) 시, 해당 공고 엔티티에 대해 DB 수준의 `PESSIMISTIC_WRITE` 락을 획득하여 트랜잭션이 완료될 때까지 다른 수정을 차단합니다.

### **2.2 중복 지원 방지 로직**
* `CompanyApplication` 테이블에 `company_idx`와 `user_idx`를 복합 유니크 제약 조건(`UniqueConstraint`)으로 설정했습니다.
* 서비스 계층에서 `existsBy...` 쿼리를 통해 1차 검증을 수행하여 중복 지원 시 예외를 발생시킵니다.

---

## 3. 공고 추천 알고리즘 (Recommendation Logic)

단순 최신순 정렬을 넘어, 사용자 반응도를 기반으로 한 가중치 산정 방식을 채택하고 있습니다.

### **3.1 가중치 산정 공식**
사용자의 상호작용 빈도에 따라 아래와 같은 우선순위 점수를 부여합니다.
> **Score = (Favorite Count × 2) + (View Count)**

* **가중치 이유**: '관심 등록'은 '단순 조회'보다 훨씬 높은 구직 의사를 나타내므로 2배의 가중치를 부여합니다.
* **정렬 순서**: 계산된 점수 내림차순 ➔ 최신 업데이트순(`updatedAt`) 내림차순.

---

## 4. 데이터베이스 구조 (Domain Models)



| Entity | Description | Core Responsibility |
| :--- | :--- | :--- |
| **Company** | 공고 본체 | 모집 요강, 기술 스택, 급여 범위, 상태값 관리 |
| **CompanyApplication** | 지원 내역 | 지원 유저 정보 및 지원 시점 기록 (N:M 관계 해소) |
| **CompanyFavorite** | 관심 공고 | 유저별 찜 목록 관리 및 인기도 점수 기여 |

---

## 🛠 핵심 코드 흐름 (Core Flow)

### **지원자 명단 조회 (Performance Optimization)**
지원자 목록을 가져올 때 성능 최적화를 위해 `JOIN FETCH`를 사용하여 N+1 문제를 방지합니다.

```java
@Query("""
    SELECT ca FROM CompanyApplication ca
    JOIN FETCH ca.user u
    LEFT JOIN FETCH u.namecard
    WHERE ca.company.idx = :companyIdx
    ORDER BY ca.createdAt DESC
""")
List<CompanyApplication> findApplicantsByCompanyIdx(@Param("companyIdx") Long companyIdx);