# MySQL 다운그레이드 과정

프로젝트를 진행하며 MySQL의 버전을 8.0.11로 통일하기로 결정되었다.  
현재 로컬 노트북에는 8.0.17버전의 DB를 사용하고 있었기 때문에 이를 다운그레이드 해야 했다.

### brew를 활용하여 다운그레이드
- 장점 : 환경 변수 설정과 같은 문제를 같이 해결해 주기 때문에 편리함
- 단점 : 세부 버전을 선택하는 것이 어려움. 크게 8.0, 5.7과 같은 버전만 선택할 수 있고 8.0.11과 같은 버전은 선택이 어려움.

### MySQL 다운로드 사이트에서 다운로드
#### 1. 먼저 기존에 설치되어 있던 데이터베이스를 삭제  
__시스템 환경설정__ 에 들어가서 MySQL을 선택  
<img width="667" alt="스크린샷 2021-05-05 오후 8 31 19" src="https://user-images.githubusercontent.com/42570260/117139245-fc2fb380-ade6-11eb-96fb-7af7a1ec80fa.png">    

#### 2. MySQL 삭제 버튼 클릭
<img width="667" alt="스크린샷 2021-05-05 오후 8 26 53" src="https://user-images.githubusercontent.com/42570260/117139459-3c8f3180-ade7-11eb-826b-214acad2f42f.png">

#### 3. 원하는 MySQL 버전을 설치 후 다운로드 실행
<img width="1526" alt="스크린샷 2021-05-05 오후 8 33 53" src="https://user-images.githubusercontent.com/42570260/117139994-ce973a00-ade7-11eb-9d2a-d2ed7b5321ce.png">

#### 4. 다운로드 받은 패키지 파일을 실행해주면 자동적으로 설치됨
<img width="673" alt="스크린샷 2021-05-05 오후 8 38 04" src="https://user-images.githubusercontent.com/42570260/117140481-6b59d780-ade8-11eb-9448-a99a2423e001.png">

#### 5. 터미널에서 환경 변수 설정
모든 폴더에서 MySQL을 실행할 수 있도록 하기 위해서는 환경 변수를 따로 설정해주어야 함
아래 명령어로 /etc/profile 명령어를 실행
```
sudo vi /etc/profile
```  
맨 마지막 줄에 MySQL 환경 변수 지정
```
export PATH=${PATH}:/usr/local/mysql/bin
```
`wq!`명령어로 저장후 다음 명렁어를 실행
```
source /etc/profile
```
터미널을 종료하고 다시 키면 어느 경로에서도 mysql을 실행하는 것이 가능
```
mysql -V
```
명령어로 실행하면 mysql 버전을 확인하는 것이 가능  
<img width="571" alt="스크린샷 2021-05-05 오후 9 34 03" src="https://user-images.githubusercontent.com/42570260/117141544-a14b8b80-ade9-11eb-9887-c7fe0fcde1e6.png">

