## 5.2(일)
### 사용하고 싶은 기술   
- Spring boot 2.XX (Spring Event 포함)
- JPA (Spring Data Jpa)
- Querydsl
- Java 8 이상
- Database : Mysql 5.7 이상, H2
- API Docs : Swagger / Rest docs
- Aws : RDS(+Cluster 구축), EC2, Launch template, AMI, S3, Auto scaling group, Target group, Load balancer, Route 53, Code deploy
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
- Java 컨벤션 : [캠퍼스 핵데이 Java 코딩 컨벤션](https://naver.github.io/hackday-conventions-java/)
- Git commit 컨벤션 : [AngularJS Commit Message Conventions](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)

### Git flow
- [Git 브랜치 전략](https://velog.io/@jinuku/Git-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5), [Git 브랜치의 종류 및 사용법 (5가지)](https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html)
- master <-> develop <-> feature

### 이번주 목표
- 환경 구축 : Mysql 5.7, Rest Docs 설정(+ Mockito), Logback 설정
- 문서 작성 틀 : 이슈 컨벤션, Wiki 컨벤션, branch명 컨벤션