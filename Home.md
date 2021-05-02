## 5.2(일)
### 사용하고 싶은 기술   
- Spring boot 2.X
- JPA : Querydsl
- Java 8 이상
- Database : Mysql 5.7 이상, H2
- API Docs : Swagger / Rest docs
- Aws : RDS(+Cluster 구축), EC2, Launch template, S3, Auto scaling group, Targer group, Load balancer, Route 53, Code deploy
- CI : Travis / Jenkins
- ELK
- Logback : [Logback 성훈 1](https://www.notion.so/seonghun127/Spring-logback-1-0c0a2a511cd44c0ba3b79e3df2d2716f), [Logback 성훈 2](https://www.notion.so/seonghun127/Spring-logback-2-a389d1c20c624b8ea17e10ce7d543cf8)
- Nginx
- Spring batch

### 테스트   
- 단위 테스트
- 통합 테스트
#### 반드시 커버리지 80% 이상

### 기능
- CRUD
- 개인 활동 이력 조회 : 게시물 기준

#### Advanced
- 개인 최근 게시물 업로드 기준 일정 기간이 지나면 휴면 계정 전환

### 도메인
- 회원 : 휴면 회원, 활동 회원
- 게시물

### 컨벤션
- 자바 컨벤션
- 커밋 컨벤션
- master <-> develop <-> feature

### 이번주 목표
- 환경 구축 : Mysql 5.7, Rest Docs 설정(+ Mockito), Logback 설정
- 문서 작성 틀 : 이슈 컨벤션, git flow, Wiki 컨벤션, branch명 컨벤션