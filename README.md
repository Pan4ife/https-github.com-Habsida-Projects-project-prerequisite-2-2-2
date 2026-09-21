User Manager — Spring MVC + Hibernate

학습용 사용자 관리 웹 애플리케이션입니다. Spring Boot 없이 Spring MVC와 Hibernate(JPA)를 Java Config로 직접 구성하여 CRUD 시나리오를 구현했습니다. (Habsida 교육 과정 과제)
설명
사용자 목록 조회, 등록, 수정, 삭제를 지원하며 서버 측 검증을 적용했습니다.
이 프로젝트는 이후 Spring Boot로 마이그레이션되어 Security, Bootstrap, REST API로 발전했습니다. (하단 발전 과정 참고)
스택
Spring MVC — 웹 계층, Java Config(`AppInit`, `WebConfig`) 기반 구성
Spring ORM + Hibernate 5.6 — JPA(`EntityManager`) 기반 데이터 접근
Hibernate Validator 6 — 서버 측 검증 (Bean Validation)
Thymeleaf 3 — 서버 사이드 렌더링 (`thymeleaf-spring5`)
MySQL 8 — 데이터베이스
Maven — 빌드 (WAR 패키징)
Tomcat 9 — 배포 (Servlet API 4.0)
Java 17
아키텍처
```
Controller (@Controller)
        ↓
Service (@Service @Transactional)   ← 비즈니스 로직, 트랜잭션
        ↓
DAO (@Repository)                   ← EntityManager로 직접 구현
        ↓
Entity (@Entity)                    ← 데이터 모델
        ↓
MySQL
```
Endpoints
Method	URL	설명
GET	`/users`	사용자 목록
GET	`/users/new`	등록 폼
POST	`/users`	사용자 등록
GET	`/users/{id}/edit`	수정 폼
POST	`/users/{id}`	수정 내용 저장
POST	`/users/{id}/delete`	사용자 삭제
검증
서버 측 Bean Validation (`@Valid` + `BindingResult`):
이름 / 성 — 필수, 1~50자, 문자만 허용 (러시아어 또는 영어)
나이 — 필수, 1~150
검증에 실패하면 입력 화면으로 돌아가 오류 메시지를 표시하고, 성공하면 목록으로 redirect합니다.
실행
MySQL 8을 설치하고 데이터베이스를 생성합니다.
```sql
   CREATE DATABASE mvc_hibernate_db;
```
`src/main/resources/db.properties`에 본인의 DB 계정 정보를 입력합니다.
```properties
   db.username=YOUR_USERNAME
   db.password=YOUR_PASSWORD
```
WAR 파일을 빌드합니다.
```bash
   mvn clean package
```
`target/*.war`를 Tomcat 9에 배포한 뒤 `/users`로 접속합니다. (컨텍스트 경로는 배포 설정에 따라 다를 수 있습니다.)
최초 실행 시 Hibernate가 `users` 테이블을 자동 생성합니다 (`hibernate.hbm2ddl.auto=update`).
프로젝트 구조
```
src/main/
├── java/web/
│   ├── config/         — Java Config (AppConfig, WebConfig, AppInit)
│   ├── controller/     — HTTP 엔드포인트
│   ├── service/        — 비즈니스 로직, 트랜잭션
│   ├── dao/            — EntityManager 기반 DAO
│   └── model/          — JPA 엔티티
├── resources/
│   └── db.properties
└── webapp/WEB-INF/pages/  — Thymeleaf 템플릿 (목록, 등록, 수정)
```
구현 내용
구성 요소	역할
`AppConfig`	`DataSource`, `LocalContainerEntityManagerFactoryBean`, `JpaTransactionManager` 설정
`User`	JPA 엔티티 + Bean Validation 어노테이션
`UserDaoImpl`	`EntityManager`로 `persist` / `find` / `merge` / `remove` 구현
`UserServiceImpl`	DAO 호출, `@Transactional` 적용
`UserController`	`@Valid` + `BindingResult` 검증, 처리 후 redirect
발전 과정
같은 사용자 관리 앱을 단계별로 발전시켰습니다.
단계	저장소	내용
1	mvc-hibernate (현재)	Spring MVC + Hibernate CRUD
2	spring-boot-task	Spring Boot 마이그레이션, Spring Data JPA
3	spring-security-task	Spring Security 인증/인가
4	bootstrap-task	Bootstrap 5 UI
5	rest-api-task	REST API + JavaScript
