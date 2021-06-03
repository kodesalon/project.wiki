- [1. Jenkins란?](#1-jenkins란)
    - [Jenkins를 선택하게 된 이유](#jenkins를-선택하게-된-이유)
- [2. 설치 및 실행](#2-설치-및-실행)
- [3. Slack 연동](#3-slack-연동)   
    - [1. Slack에서 Jenkins app 추가](#1-slack에서-jenkins-app-추가)   
    - [2. Jenkins에 Slack plugin 추가](#2-jenkins에-slack-plugin-추가)   
    - [3. Jenkins job 설정](#3-jenkins-job-설정)   
- [참조](#참조)


## 1. Jenkins란?

- 소프트웨어 개발 시 지속적 통합(continuous integration) 서비스를 제공하는 툴이다. 다수의 개발자들이 하나의 프로그램을 개발할 때 버전 충돌을 방지하기 위해 각자 작업한 내용을 공유 영역에 있는 Git등의 저장소에 빈번히 업로드함으로써 지속적 통합이 가능하도록 해 준다. by [위키백과](https://ko.wikipedia.org/wiki/%EC%A0%A0%ED%82%A8%EC%8A%A4_(%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4))

### Jenkins를 선택하게 된 이유

- Sonarqub 연동, 빌드 자동화 및 무중단 배포를 하기 위해서 CI툴이 필요했고, Jenkins는 가장 오래된 CI툴이자 많은 기업에서 사용하고 있으며 EC2에 대한 공부도 같이 하면서 프로젝트를 진행하기로 했기 때문에 사용하게 되었다.

## 2. 설치 및 실행

- EC2(Amazon Linux 2)에 접속이 되어있다는 가정하에 설치
1. `sudo yum update –y` : yum 최신화
2. `sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo` : `https://pkg.jenkins.io/redhat-stable/jenkins.repo` 파일을 다운받아`jenkins.repo` 라는 이름으로 젠킨스 설치 경로인`/etc/yum.repos.d`에 저장
3. `sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key` : jenkins 설치 시, 파일들이 신뢰할 수 있는 소스인지를 증명하기 위해 GPG 키링에`jenkins.io.key` GPG 키를 rpm에 추가
4. `sudo yum install -y jenkins` : jenkins 설치

    ![ec2 jenkins install](https://user-images.githubusercontent.com/44643805/118359736-e036c980-b5bf-11eb-8a3b-237198042ca8.png)

5. `sudo yum install java-11-amazon-corretto` : java-11-amazon-corretto 설치 (java 11버전 설치)

    <img width="479" alt="ec2 java-11-amazon-corretto install" src="https://user-images.githubusercontent.com/44643805/118359746-e6c54100-b5bf-11eb-8ba7-989166eac77a.png">

6. `sudo service start jenkins` : jenkins 실행 (= `sudo systemctl start jenkins.service` )
7. `sudo servcie jenkins status` : jenkins 상태 확인 (= `systemctl status jenkins.service`)

    <img width="679" alt="ec2 jenkins status" src="https://user-images.githubusercontent.com/44643805/118359766-fcd30180-b5bf-11eb-8751-6767d7015087.png">

    - 실행중임을 확인
8. `sudo amazon-linux-extras install -y nginx1` : reverse proxy를 활용하기위해 NginX 설치
    - Amazon Linux 2에서는 yum을 통한 nginx 설치가 지원되지  않는다.
9. `nginx -v` : 버전 확인

    <img width="253" alt="ec2 nginx version" src="https://user-images.githubusercontent.com/44643805/118359772-0197b580-b5c0-11eb-9924-e7604f5ff1df.png">
10. `sudo servcie nginx enable` : 부팅 시 nginx 실행 (= `systemctl enable nginx.service`)
11. `sudo servcie nginx start` : nginx 실행 (= `systemctl start nginx.service`)
12. `sudo servcie nginx status` : nginx 상태 확인 (= `systemctl status nginx.service`)

    ![ec2 nginx status](https://user-images.githubusercontent.com/44643805/118359782-0c524a80-b5c0-11eb-9c2f-9098f4ca54a8.png)

13. `sudo vim /etc/nginx/nginx.conf` : nginx 설정 파일 열기
    - 80번 포트(Nginx)로 들어올 시 8080번 포트(Jenkins)로 연결해주는 아래의 설정을 추가해줘야 한다.
    - AWS EC2 메인 창 - 보안 그룹 - EC2에 연결되는 보안 그룹의 인바운드 규칙 편집을 통해서 8080 포트를 제거하고 80(HTTP), 443(HTTPS) 포트를 추가해준다.   

    ```
    server_name localhost;

    location / {
    		proxy_pass http://localhost:8080;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
    }
    ```

    <img width="467" alt="ec2 nginx conf" src="https://user-images.githubusercontent.com/44643805/118359798-170cdf80-b5c0-11eb-872d-32686f4a795d.png">

14. `sudo servcie nginx restart` : nginx 재실행 (= `systemctl restart nginx.service`)

15. 브라우저에서 `http://EC2's public ip` : 입력하면 Jenkins로 접속

    ![ec2 jenkins access](https://user-images.githubusercontent.com/44643805/118359807-1e33ed80-b5c0-11eb-8886-063acbb60266.png)

    - `sudo vi /var/lib/jenkins/secrets/initialAdminPassword` : 해당 명령어 입력하면 보이는 초기 접속 패스워드를 위에 브라우저에 입력
16. Jenkins 설치
    - 좌측의 `install suggested plugins` 설치

    ![ec2 jenkins install plugin](https://user-images.githubusercontent.com/44643805/118359875-5c311180-b5c0-11eb-9296-ad6f4e7ace67.png)

17. 관리자 계정 생성

    ![ec2 jenkins admin create](https://user-images.githubusercontent.com/44643805/118359929-7b2fa380-b5c0-11eb-98ee-d5fa505dbb43.png)

18. URL 설정
    - 추후 변경 가능

        ![ec2 jenkins url](https://user-images.githubusercontent.com/44643805/118359934-808cee00-b5c0-11eb-978d-9b69cce230c3.png)

18. 설치 완료

    ![ec2 jenkins complete](https://user-images.githubusercontent.com/44643805/118359942-8682cf00-b5c0-11eb-9a02-e5ea64e8faa6.png)

## 3. Slack 연동

### 1. Slack에서 Jenkins app 추가

- 하단의 `Add apps` 클릭

<img width="246" alt="slack add app" src="https://user-images.githubusercontent.com/44643805/120685446-cdd2f000-c4da-11eb-906d-7c93210df424.png">


- `Jenkins CI ADD` 클릭

    <img width="412" alt="slack add jenkins" src="https://user-images.githubusercontent.com/44643805/120685493-d88d8500-c4da-11eb-8f00-3162ae7fbb5d.png">

- `ADD to Slack` 클릭

    ![slack add to slack](https://user-images.githubusercontent.com/44643805/120685507-dd523900-c4da-11eb-900e-74d31a0ee72a.png)

- 알림 받기를 원하는 채널 추가 후, `Add Jenkins CI integration` 클릭

    <img width="973" alt="slack post to channel" src="https://user-images.githubusercontent.com/44643805/120685520-e216ed00-c4da-11eb-955e-f4e1d81d346b.png">

- 아래와 같이 Jenkins 설정 가이드가 나오는데 가이드 절차에 따라 설정
    - Step 3의 `Team Subdomain`과  `Integration Token Credential ID`는 Jenkins 설정에 필요한 값으로 기억해두는 것이 좋다.

    <img width="881" alt="slack jenkins ci step" src="https://user-images.githubusercontent.com/44643805/120685542-e80cce00-c4da-11eb-8696-4eb3479f756b.png">

### 2. Jenkins에 Slack plugin 추가

- Jenkins 관리 - 플러그인 관리에 들어가 `Slack Notification` 플러그인 추가

    ![jenkins slack plugin install](https://user-images.githubusercontent.com/44643805/120685557-ecd18200-c4da-11eb-8b1b-ade9feec1a92.png)

- 시스템 설정 - Slack 설정
    - Workspace 항목에 `Team Subdomain` 입력, Default channel에 알림받고 싶은 채널명 입력

        ![jenkins slack](https://user-images.githubusercontent.com/44643805/120685571-f22ecc80-c4da-11eb-99ba-c8b927537df5.png)

    - Credential `Add` 를 눌러 `Secret text` 추가 및  `Integration Token Credential ID` 입력

        ![jenkins slack credential](https://user-images.githubusercontent.com/44643805/120685599-f78c1700-c4da-11eb-98c2-151563249350.png)

    - 첫 번째 사진의 `Test Connection` 클릭 시 아래와 같이 테스트 알림이 온다.

        <img width="503" alt="jenkins slack test connection" src="https://user-images.githubusercontent.com/44643805/120685606-fc50cb00-c4da-11eb-9ba0-6c545d2865de.png">

### 3. Jenkins job 설정

- Slack에 알림을 보낼 job 설정의 `빌드 후 조치` 추가

    ![jenkins post-build](https://user-images.githubusercontent.com/44643805/120685627-ffe45200-c4da-11eb-8549-bd1a0fab1588.png)

- 원하는 알림 항목에 체크 후 저장

    ![jenkins post-build 2](https://user-images.githubusercontent.com/44643805/120685643-0377d900-c4db-11eb-8d56-7705c5104d27.png)

## 참조

[Jenkins Redhat Packages](https://pkg.jenkins.io/redhat-stable/)

[Jenkins 빌드 서버 설정 - AWS 공식 문서](https://aws.amazon.com/ko/getting-started/hands-on/setup-jenkins-build-server/)

[연습: Jenkins와 함께 자동화 사용 - AWS 공식 문서](https://docs.aws.amazon.com/ko_kr/systems-manager/latest/userguide/automation-jenkins.html)

[Amazon Linux 2를 실행하는 EC2 인스턴스의 Extras 라이브러리에서 소프트웨어 패키지를 설치하려면 어떻게 해야 합니까? - AWS 공식 문서](https://aws.amazon.com/ko/premiumsupport/knowledge-center/ec2-install-extras-library-software/)

[Setting up a CI/CD pipeline by integrating Jenkins with AWS CodeBuild and AWS CodeDeploy](https://aws.amazon.com/ko/blogs/devops/setting-up-a-ci-cd-pipeline-by-integrating-jenkins-with-aws-codebuild-and-aws-codedeploy/)

[AWS와 Ubuntu로 nginx reverse-proxy와 pm2로 nodejs 무중단 서비스 만들기](https://velog.io/@pinot/AWS-Ubuntu%EB%A1%9C-nginx-reverse-proxy-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)

[EC2 (Amazon Linux 1) 에 Jenkins 설치하기](https://jojoldu.tistory.com/441)

[AWS EC2에 Jenkins 설치하기](https://velog.io/@yundleyundle/AWS-EC2%EC%97%90-Jenkins-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)