- [1. RDS란?](#1-rds란)
  * [1. RDS를 사용하는 이유?](#1-rds를-사용하는-이유)
- [2. RDS 인스턴스 생성](#3-rds-인스턴스-생성)
  * [1. 데이터베이스 생성](#1-데이터베이스-생성)
  * [2. 데이터베이스 엔진 유형 선택](#2-데이터베이스-엔진-유형-선택)
  * [3. Mysql 버전 선택](#3-mysql-버전-선택)
  * [4. 템플릿 선택](#4-템플릿-선택)
  * [5. 설정](#5-설정)
  * [6. DB 인스턴스 크기](#6-db-인스턴스-크기)
  * [7. 스토리지](#7-스토리지)
  * [8. 가용성 및 내구성](#8-가용성-및-내구성)
  * [9. 인스턴스 생성 완료](#9-인스턴스-생성-완료)
  * [10. 데이터베이스 인증](#10-데이터베이스-인증)
  * [11. 추가 구성](#11-추가-구성)
- [3. RDS 설정](#4-rds-설정)
  * [1. 파라미터 그룹 생성](#1-파라미터-그룹-생성)
  * [2. 파라미터 편집](#2-파라미터-편집)
  * [3. 파라미터 적용](#3-파라미터-적용)
- [4. RDS 접속](#5-rds-접속)
  * [1. mysql 접속](#1-mysql-접속)
  * [2. 파라미터 그룹에서 설정한 값 확인](#2-파라미터-그룹에서-설정한-값-확인)
- [참조](#참조)

## 1. RDS란?

- 간단하게 설명하자면, RDS는 AWS에서 지원하는 클라우드 기반 관계형 데이터베이스이다. 하드웨어 프로비저닝, 데이터베이스 설정, 패치 및 백업과 같이 잦은 운영 작업을 자동화하여 개발자가 개발에 집중할 수 있게 지원하는 서비스이다.
    - [더 자세한 내용은 공식 홈페이지 참조](https://aws.amazon.com/ko/rds/)

### 1. RDS를 사용하는 이유?

- 하드웨어 프로비저닝, 데이터베이스 설정, 패치 및 백업과 같이 잦은 운영 작업을 자동화하여 개발에 집중 가능
- 조정 가능한 용량
    - 초과하는 양의 데이터가 쌓여도 비용만 낸다면 정상적으로 서비스 가능
## 2. RDS 인스턴스 생성

- `프리 티어` 요금부과되지 않게 Mysql 설치

### 1. 데이터베이스 생성

![rds create](https://user-images.githubusercontent.com/44643805/118408306-fcba2b00-b6bf-11eb-9119-b8493f3ffcab.png)

### 2. 데이터베이스 엔진 유형 선택

- 원하는 DB엔진 설정

    ![rds engine](https://user-images.githubusercontent.com/44643805/118408311-0348a280-b6c0-11eb-98ef-68ccbca17f00.png)

### 3. Mysql 버전 선택

- 원하는 Mysql 버전 선택

    ![rds mysql version](https://user-images.githubusercontent.com/44643805/118408319-0b084700-b6c0-11eb-975d-4741ff0f28bf.png)

### 4. 템플릿 선택

- `프리 티어` 선택

    ![rds template](https://user-images.githubusercontent.com/44643805/118408323-1196be80-b6c0-11eb-9408-1317f76597bd.png)

### 5. 설정

- 아래에 빨간색 표시로 되어 있는 곳 작성

    ![rds db configuration](https://user-images.githubusercontent.com/44643805/118408326-178c9f80-b6c0-11eb-9a7c-9bcd417b1ee2.png)

### 6. DB 인스턴스 크기

- 위의 `4. 템플릿` 에서 프리티어할 경우 자동으로 설정이 되어 있으며, 다른 클래스 선택 불가

    ![rds instance class](https://user-images.githubusercontent.com/44643805/118408333-21ae9e00-b6c0-11eb-8bb8-c9a9e91b735b.png)

### 7. 스토리지

- `스토리지 자동 조정` 기능은 프리티어라도 요금이 발생할 수 있다. 따라서, 반드시 해제해줘야 한다.

    ![rds storage](https://user-images.githubusercontent.com/44643805/118408339-26735200-b6c0-11eb-8b05-06b314bbbbf2.png)

### 8. 가용성 및 내구성

- 해당 기능도 요금이 발생할 수 있지만, `프리 티어`일 경우 대기 인스턴스 생성하지 않도록 디폴트로 설정되어 있으므로 넘어가면 된다.

    ![rds az](https://user-images.githubusercontent.com/44643805/118408345-2a9f6f80-b6c0-11eb-9945-4a6e8d5dd3cb.png)

### 9. 인스턴스 생성 완료

- `퍼블릭 액세스 기능` 을 `예`로 해준 이유는 다른 VPC의 EC2에서 접근이 가능하도록 해주기 위해서이다.
    - `VPC 피어링` 방법도 있지만, 요금이 발생할 수도 있다고하여 이와 같이 설정해주었다.
- 동일한 VPC 내에 있는 EC2에 접속하게 할 경우에는 `아니오` 를 선택하고 `기존 VPC 보안 그룹`을 선택해주면 된다.

![rds connect](https://user-images.githubusercontent.com/44643805/118408349-2ffcba00-b6c0-11eb-98ad-77b1ee5765c0.png)

### 10. 데이터베이스 인증

- 원하는 옵션을 선택한다.

    ![rds verification](https://user-images.githubusercontent.com/44643805/118408355-34c16e00-b6c0-11eb-9ee4-981f135ccb14.png)

### 11. 추가 구성

- `자동 백업 활성화` 기능은 프리티어라도 요금이 발생할 수 있다. 따라서, 반드시 해제해줘야 한다.

    ![rds addiitional configuration](https://user-images.githubusercontent.com/44643805/118408356-3a1eb880-b6c0-11eb-888e-0145d5efbc4d.png)

    ![rds addiitional configuration2](https://user-images.githubusercontent.com/44643805/118408363-41de5d00-b6c0-11eb-8779-0ae357dd1272.png)

3 4. RDS 설정

### 1. 파라미터 그룹 생성

- `파라미터 그룹 생성` 버튼 클릭 및 그룹 이름 작성

    <img width="1623" alt="rds parameter create button" src="https://user-images.githubusercontent.com/44643805/118408367-4571e400-b6c0-11eb-889c-6c00a0e473b6.png">

    <img width="814" alt="rds parameter create" src="https://user-images.githubusercontent.com/44643805/118408369-4acf2e80-b6c0-11eb-9152-6d19ca93eaa4.png">

### 2. 파라미터 편집

1. 시간대(time_zone) 설정
    - `time_zome` 검색 후 `Asia/Seoul` 설정

        <img width="1314" alt="rds timezone" src="https://user-images.githubusercontent.com/44643805/118408375-4efb4c00-b6c0-11eb-81d5-58abdaf09954.png">

2. 문자열 집합(Character set) `utf8mb4` 설정
    - 5.6~ 5.7 까지는 디폴트 `latin1`
        - 8.0.1 부터 디폴트 `latin1` 에서 `utf8mb4` 로 변경됨 (현재 8.0.11 버전이기 때문에 해당 과정은 넘어가도 된다.)
    - `utf8mb4` 으로 변경해주는 이유는 Emoji도 사용하기 위해서이다. Emoji를 사용하지 않을 경우애는 `utf8` 로 변경해주면 된다.
    - `character` 검색 후 6개의 모든 항목 `utf8mb4` 로 설정해주면 된다.
        - `character_set_client`
        - `character_set_connection`
        - `character_set_database`
        - `character_set_filesystem`
        - `character_set_results`
        - `character_set_server`

        <img width="1311" alt="rds character set" src="https://user-images.githubusercontent.com/44643805/118408378-5589c380-b6c0-11eb-8229-6cf51b0beed9.png">

3. 문자 간 정렬(Collation) `utf8mb4_general_ci` 설정
    - 5.6 ~ 5.7 까지는 디폴트 `utf8mb4_general_ci`
        - 8.0.1 부터 디폴트 `utf8mb4_general_ci` 에서 `utf8mb4_0900_ai_ci` 로 변경 (현재 8.0.11 버전이기 때문에 해당 과정 적용 필요)
    - `Collation` 검색 후 아래 항목들 `utf8mb4_general_ci` 로 설정
        - `collation_connection`
        - `collation_database`

            <img width="524" alt="rds collation connect" src="https://user-images.githubusercontent.com/44643805/118408382-5de1fe80-b6c0-11eb-97be-bc5c40eba93d.png">

            ![rds collation server](https://user-images.githubusercontent.com/44643805/118408384-60dcef00-b6c0-11eb-99b0-383ebee5b347.png)

### 3. 파라미터 적용

1. 데이터베이스 `수정` 버튼 클릭

    <img width="1338" alt="rds modify" src="https://user-images.githubusercontent.com/44643805/118408392-69352a00-b6c0-11eb-85ed-06f120de00c8.png">

2. 데이터베이스 옵션 - DB 파라미터 그룹 에서 생성한 파라미터 그룹 설정 및 `계속` 버튼 클릭

    <img width="762" alt="rds db parameter change" src="https://user-images.githubusercontent.com/44643805/118408397-6fc3a180-b6c0-11eb-88b5-8c18163fd68f.png">

3. 수정 예약에서 `즉시 적용` 후 `DB 인스턴스 수정 버튼 클릭`

    <img width="741" alt="rds modification async apply" src="https://user-images.githubusercontent.com/44643805/118408401-7520ec00-b6c0-11eb-814b-d49f5a877a40.png">

    - 즉시 적용을 하더라도 반영이 되지 않을 경우가 있는데 그럴 경우에는 `재부팅`을 해주면 된다.

## 4. RDS 접속

### 1. mysql 접속

- `mysql -h 엔드포인트 주소 -u 마스터아이디 -p`

    ![rds endpoint](https://user-images.githubusercontent.com/44643805/118408407-7c47fa00-b6c0-11eb-9fcb-9b30c18cfcd6.png)

    ![rds mysql login](https://user-images.githubusercontent.com/44643805/118408414-810cae00-b6c0-11eb-9872-2763e0184179.png)

### 2. 파라미터 그룹에서 설정한 값 확인

1. 시간대 
    - `SHOW VARIABLES WHERE VARIABLE_NAME LIKE 'time%';`

        ![rds mysql time](https://user-images.githubusercontent.com/44643805/118408416-8538cb80-b6c0-11eb-9f34-967da416d594.png)

2. Character set, Collation
- `SHOW VARIABLES WHERE VARIABLE_NAME LIKE 'c%'`
    - `collation_connection`, `collation_database`  가 `utf8mb4_general_ci`로 되어있지 않고, default로 되어있기 때문에 쿼리를 통해 변경을 해줘야 한다.

        ![rds mysql parameter group](https://user-images.githubusercontent.com/44643805/118408420-88cc5280-b6c0-11eb-9dd3-5a3a02a342c4.png)

    - `ALTER DATABASE 데이터베이스명 CHARACTER SET = 'utf8mb4' COLLATE = 'utf8mb4_general_ci';` 입력
        - 그래도 안될 경우 `set 'Variable_name' = utf8mb4_general_ci`

        ![rds mysql parameter group2](https://user-images.githubusercontent.com/44643805/118408427-8bc74300-b6c0-11eb-828d-eee4fac9cd61.png)

## 참조

[AWS 프리 티어가 적용되는 Amazon RDS 데이터베이스 인스턴스를 시작하려면 어떻게 해야 합니까?](https://aws.amazon.com/ko/premiumsupport/knowledge-center/free-tier-rds-launch/)

[MySQL Character Set 과 utf8mb4](https://hoing.io/archives/13254)

[Charset and Collation Settings Impact on MySQL Performance](https://www.percona.com/blog/2019/02/27/charset-and-collation-settings-impact-on-mysql-performance/)

[MySQL 8 의 character set 과 collation 변경 사항](https://www.lesstif.com/dbms/mysql-8-character-set-collation-91947077.html)

[AWS RDS 에서 MySql 한글 및 이모지 처리 (utf8, utf8mb4)](https://blog.gangnamunni.com/post/aws-rds-mysql-utf8mb4/)

[[AWS] RDS 인스턴스 생성 및 외부 접속](https://leveloper.tistory.com/18)