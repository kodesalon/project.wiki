- [1. EC2란?](#1-ec2란)   
- [2. EC2를 선택한 이유](#2-ec2를-선택한-이유)   
- [3. EC2 인스턴스 생성](#3-ec2-인스턴스-생성)   
    - [1. 인스턴스 시작](#1-인스턴스-시작)
    - [2. AMI 설정](#2-ami-설정)
    - [3. 인스턴스 유형 선택](#3-인스턴스-유형-선택)
    - [4. 인스턴스 세부정보 구성](#4-인스턴스-세부정보-구성)
    - [5. 스토리지 구성](#5-스토리지-구성)
    - [6. 태그 추가](#6-태그-추가)
    - [7. 보안 그룹 추가](#7-보안-그룹-추가)
    - [8. 인스턴스 검토](#8-인스턴스-검토)
    - [9. 인스턴스 생성 완료](#9-인스턴스-생성-완료)

- [4. EC2 설정](#4-ec2-설정)   
    - [1. 탄력적 IP 주소 할당](#1-탄력적-ip-주소-할당)
    - [2. 탄력적 IP를 인스턴스에 연결](#2-탄력적-ip를-인스턴스에-연결)
    - [3. 탄력적 IP 인스턴스 연결 확인](#3-탄력적-ip-인스턴스-연결-확인)
- [5. EC2 서버 접속](#5-ec2-서버-접속)   
    - [1. SSH 접속](#1-ssh-접속)
    - [2. EC2 서버 설정](#2-ec2-서버-설정)
- [참조](#참조)   

## 1. EC2란?

- 간단하게 설명하자면, AWS 클라우드 서비스에서 제공하는 가상 컴퓨팅 환경이라고 보면 된다.
    - [더 자세한 내용은 공식 홈페이지 참조](https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/concepts.html)

## 2. EC2를 선택한 이유

- 외부에서도 접근이 가능한 24시간 작동하는 서버
- 로그 관리, 모니터링, 네트워크 관리 등을 기본적으로 지원
- 가입 시 1년간 무료(프리티어)로 이용 가능
- 많은 기업에서 AWS를 사용하므로 추후에 AWS 사용 경험이 도움이 된다고 생각

## 3. EC2 인스턴스 생성

### 1. 인스턴스 시작

![ec2 instance create](https://user-images.githubusercontent.com/44643805/117567880-27711600-b0f9-11eb-9229-1b93475bb142.png)

### 2. AMI 설정

![ec2 ami](https://user-images.githubusercontent.com/44643805/117567888-31931480-b0f9-11eb-8d8c-c648d7418a49.png)

- `Amazon Linux 2 AMI`를 선택한 이유
    - Amazon이 개발하고 있기 때문에 지원받기 쉽다.
    - AWS의 각종 서비스와 상성이 좋다.
    - Amazon 독자적인 개발 레포지터리를 사용하여 yum이 빠르다.
    - **결과적으로, AWS를 사용하는데 AWS에서 지원하는 운영체제를 선택하지 않을 이유가 없다.**

### 3. 인스턴스 유형 선택

- 프리티어에서 사용할 수 있는 `t2.micro` 선택 후 다음 버튼 클릭

![ec2 instance type](https://user-images.githubusercontent.com/44643805/117567901-3c4da980-b0f9-11eb-8e05-231b7ea7ebd1.png)

### 4. 인스턴스 세부정보 구성

- 별다른 설정없이 다음 버튼 클릭

![ec2 instance detail](https://user-images.githubusercontent.com/44643805/117567903-41125d80-b0f9-11eb-95c4-afec9ccc0790.png)

### 5. 스토리지 구성

- 프리티어에서 `최대 30GB` 까지 이용가능하기 때문에 `30`으로 변경 후 다음 버튼 클릭

    ![ec2 storage](https://user-images.githubusercontent.com/44643805/117567908-4374b780-b0f9-11eb-94cd-a61916ea5062.png)

### 6. 태그 추가

- 웹 콘솔에 표기될 `Name` 태그 추가. EC2에 이름을 붙인다는 개념

    ![ec2 tag](https://user-images.githubusercontent.com/44643805/117567921-4e2f4c80-b0f9-11eb-9576-a38ec1a1a9f5.png)

### 7. 보안 그룹 추가

- 보안 그룹 이름 변경 + SSH 내 IP로 설정 + 사용자 지정 TCP 포트 8080 설정 + HTTPS 설정

    ![ec2 firewall](https://user-images.githubusercontent.com/44643805/117568135-dd3c6480-b0f9-11eb-86f1-77aed51b1ff2.png)

    - 지정된 IP에서만 SSH 접속 가능하도록 하는 편이 좋다.
        - 다른 장소에서 접속해야 할 경우에는 해당 장소의 IP를 SSH에 추가한다.

 

### 8. 인스턴스 검토

- 시작하기 버튼 클릭

    ![ec2 instance check](https://user-images.githubusercontent.com/44643805/117567932-58e9e180-b0f9-11eb-936d-e39721887ca0.png)

- `pem` 키는 인스턴스 접근을 위해 필요하기 때문에, 절대 유출되면 안된다. 그러므로 키 페어 다운로드 후 안전한 장소에 저장해야한다.

    ![ec2 pem](https://user-images.githubusercontent.com/44643805/117567941-6010ef80-b0f9-11eb-989b-396e5fb6435e.png)

### 9. 인스턴스 생성 완료

![ec2 created](https://user-images.githubusercontent.com/44643805/117567953-656e3a00-b0f9-11eb-856f-a33c634bd87a.png)

## 4. EC2 설정

### 1. 탄력적 IP 주소 할당

- 인스턴스 생성 시, 중지 및 다시 시작 시 새 IP가 할당된다. 이렇게 매번 IP가 변경되기 때문에 이를 고정 IP를 가지게 설정해주기 위해 탄력적 IP를 할당해야 한다.

    ![ec2 elastic ip](https://user-images.githubusercontent.com/44643805/117567959-6901c100-b0f9-11eb-93d2-64df10d0e74d.png)

### 2. 탄력적 IP를 인스턴스에 연결

![ec2 eip connection](https://user-images.githubusercontent.com/44643805/117567977-75861980-b0f9-11eb-9609-eea07a140db4.png)

### 3. 탄력적 IP 인스턴스 연결 확인

- 인스턴스 탭에서 인스턴스 클릭 후 생성된 인스턴스 정보 확인

    ![ec2 eip ec2 connection](https://user-images.githubusercontent.com/44643805/117567990-7cad2780-b0f9-11eb-8ed8-ea08405eede8.png)

## 5. EC2 서버 접속

### 1. SSH 접속

- SSH 접속 시 매번 `ssh -i {pem키 위치} {EC2 IP 주소}` 를 입력해줘야 한다.
    - 이러한 번거로움없이 SSH 접속을 가능하게 하기 위해서 다운로드 받은 `pem` 키 파일을 `~./ssh/`로 복사해준다.
        1. `cp Downloads/springboot2-kodesalon.pem ~/.ssh/` : `pem`키 파일 `.ssh` 디렉토리로 복사
        2. `cd ~/.ssh` : `.ssh` 디렉토리로 이동
        3. `chmod 600 ~/.ssh/springboot2-kodesalon.pem` : `pem` 키 파일 권한 변경
        4. `ll | grep springboot2` : `springboot2` 라는 이름이 들어간 파일 확인

            <img width="421" alt="ll | grep springboot2" src="https://user-images.githubusercontent.com/44643805/117568001-83d43580-b0f9-11eb-99fe-87c327d51425.png">

        5. `vi config` : `config` 파일 생성 및 수정

            <img width="312" alt="vi config" src="https://user-images.githubusercontent.com/44643805/117568014-8898e980-b0f9-11eb-999b-27af04e57dd5.png">

            - `HostName` : 탄력적 IP 주소 입력
            - `User` : User 이름 입력
            - `IdentityFile` : `pem` 키 경로 입력
        6. `chmod 700 ~/.ssh/config` : `config` 파일 권한 변경
        7. `ll | grep config` : `config` 라는 이름이 들어간 파일 확인

            <img width="321" alt="ll | grep config" src="https://user-images.githubusercontent.com/44643805/117568017-8afb4380-b0f9-11eb-8e1b-c76bdf8c91bc.png">
        8. `ssh springboot2-kodesalon` : ssh 접속   
            ![ec2 ssh connect](https://user-images.githubusercontent.com/44643805/118361227-61dd2600-b5c5-11eb-9a49-9f45770a4384.png)    
            <img width="395" alt="ssh connected" src="https://user-images.githubusercontent.com/44643805/117568035-964e6f00-b0f9-11eb-8d1a-95a32a75a59a.png">

            - 다음부터는 위의 명령어를 통해서만 접속하면 된다.

### 2. EC2 서버 설정

1. **Java 11 설치**
    - 프로젝트가 Java 11을 사용하므로 Java 11을 설치해줘야 한다.
        1. `sudo yum install java-11-amazon-corretto` : Amazon Linux 2용 Amazon Corretto 11 설치
        2. `java -version` : java 버전 확인

            <img width="480" alt="java -version" src="https://user-images.githubusercontent.com/44643805/117568042-99495f80-b0f9-11eb-921e-cf3a402e92a2.png">

2. **타임존 변경**
    - 기본 서버 시간은 미국 시간대이므로 한국 시간대로 변경을 해줘야 한다.
        1. `sudo rm /etc/localtime` : 기존 존재하던 시간대 삭제
        2. `sudo ln -s /usr/share/zoneinfo/Asia/Seoul /etc/localtime` : Seoul시간대 정보를 localtime으로 연결

            <img width="211" alt="localtime" src="https://user-images.githubusercontent.com/44643805/117568051-a1090400-b0f9-11eb-9bc6-8feebf642949.png">

3. **Hostname 변경**
    - IP만으로 어떤 서비스의 서버인지 확인이 어렵기 때문에, 어느 서비스인지 명확하게 표현하기 위해서 Hostname을 변경해준다.
        1. `sudo hostnamectl set-hostname springboot2-kodesalon` : springboot2-kodesalon으로 hostname 변경
        2. `sudo reboot` : 변경을 적용하기 위해 서버 재부팅

            <img width="274" alt="hostname" src="https://user-images.githubusercontent.com/44643805/117568056-a49c8b00-b0f9-11eb-9d76-17de5fa8cf4e.png">

## 참조

[스프링 부트와 AWS로 혼자 구현하는 웹 서비스](http://www.kyobobook.co.kr/product/detailViewKor.laf?ejkGb=KOR&mallGb=KOR&barcode=9788965402602) 책

[Amazon Linux 2용 Amazon Corretto 11 설치 지침](https://docs.aws.amazon.com/ko_kr/corretto/latest/corretto-11-ug/amazon-linux-install.html)

[Amazon Linux 인스턴스에서 호스트 이름 변경](https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/set-hostname.html)