# Spring Log 설정

Spring에는 여러가지 Log 프레임워크가 있지만 `Spring-Boot-Starter-Web` 의존성을 추가하게 되면 3가지 기본 Log FrameWork과 이를 퍼사드 패턴으로 추상화한 클래스가 같이 추가된다.

### Java 로그 프래임워크

- Java Util Logging
- Log4J2
- Logback

### 퍼사드 패턴으로 추상화한 클래스

- Slf4j

### Logback 설정

### 1. Logback 기본 설정 경로

Intellij 기준으로 `Shift` 를 두 번 누르게 되면 `Include non-project items` 를 체크 한 후에 `DefaultLogbackConfiguration` 를 타이핑하게 되면 해당 클래스가 나오게 된다.

<img width="671" alt="스크린샷 2021-05-10 오후 3 49 22" src="https://user-images.githubusercontent.com/42570260/117644750-c6af0f80-b1c4-11eb-8365-0173cfaacc61.png">

`DefaultLogbackConfiguration` 파일이 열리게 되면 그 파일에 포커스를 두고 `option` + `f1` 를 누르거나 Project에서 사진에 표시된 버튼을 누르게 되면 해당 클래스가 있는 패키지가 열리게 된다.

<img width="415" alt="스크린샷 2021-05-10 오후 3 54 17" src="https://user-images.githubusercontent.com/42570260/117644857-e6dece80-b1c4-11eb-8e38-cd10f8ed2107.png">

`logback` 패키지 안에는 4개의 xml 파일이 존재한다. `base.xml` , `console-appender.xml` , `default.xml`, `file-appender.xml` 4가지의 xml파일을 `include` 하게 되면 custom한 로그를 설정할 수 있다.

<img width="424" alt="스크린샷 2021-05-10 오후 3 55 27" src="https://user-images.githubusercontent.com/42570260/117644938-f9590800-b1c4-11eb-9445-57c779ef1f9e.png">

## 2. 각각의 xml 파일의 역할

- `base.xml` : logback의 기본적으로 다른 3개의 xml 파일을 `include` 하는 역할을 하며 LOG_FILE이라는 변수에 값을 지정하는 것과, CONSOLE과 FILE을 appender로 지정하는 역할을 담당
- `defaults.xml` :  출력되는 로그의 형태를 변환해주는 클래스를 지정, `name` 속성의 값 기준으로 하위 경로에 로그 레벨을 지정해주는 역할을 담당
- `console-appender.xml` : 로그를 찍어주는 콘솔창에 관한 설정, `Layout` 이나 `Ecoder`  형태로 출력되게 지정해 줄 수 있는데 `Ecoder` 로 설정하게 되면 byte 형식의 포맷을 온전히 제어할 수 있어 기록될때마다, 혹은 언제 기록되는 시점에도 제어할 수 있다는 장점이 있기 때문에 `Encoder` 을 사용
- `file-appender.xml` : 로그를 파일로 관리하기 위한 설정

## 3. logback-spring.xml 파일

Custom한 Logback을 설정하기 위해서는 프로젝트 내부 `src/main/resources` 경로 하위에 `logback.xml` 이나 `logback-spring.xml` 파일을 생성해 주어야 한다. Spring Log Document 에서는 Log Configuration을 하기 위해서는 `logback-spring.xml` 을 권장하고 있다. 그 이유는 `-spring` 이 붙어있지 않은 경우 Spring이 온전이 로그를 초기화하지 못하기 때문이다.

### 빠르게 Logback 설정하기

*src/resources/logback-spring.xml*

```xml
<configuration>
    <include resource="org/springframework/boot/logging/logback/base.xml"/>
</configuration>
```

logback-spring.xml 파일에 이전에 봤었던 logback 라이브러리의 base.xml파일에 관한 설정들을 `include` 해주면 원래 `base.xml` 을 추가해 주면 원래 기본 로그를 사용해 줄 수 있음. 하지만 Custom하게 Logback을 설정해 주기 위해서는 다른 설정을 추가해 주어야 한다.

### RollingFileAppender 사용하기

로그를 남길 때 콘솔에만 로그를 남기게 되면 서버가 실행될 때만 로그를 확인할 수 있다는 한계가 있기 때문에 로그를 파일로 남기는 것이 중요하다. 이를 위해 `FileAppender`을 상속 받은 `RollingFileAppender` 을 활용하여 로그를 파일로 남겨야 한다.

*src/resources/logback-spring.xml*

```xml
<configuration scan="true" scanPeriod="30 seconds">
    <property name="LOG_PATH" value="./logback/log/"/>
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_PATH}app.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${LOG_PATH}backup/app-%d{yyyy-MM-dd_HH-mm}.log.zip</fileNamePattern>
            <maxHistory>2</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>%msg%n</pattern>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="FILE" />
    </root>
</configuration>
```

먼저 로그를 남길 경로를 `property` 라는 태그를 통해 `LOG_PATH` 에 로그를 남길 경로를 지정한다. 다음으로 appender의 RollingPolicy를 `TimeBasedRollingPolicy`로 설정해 준다. 이렇게 하게 되면 `%d` 뒤에 시간을 지정해서 자동으로 압축되도록 하는 정책이다. 현재 정책은 분단위로 압축 되도록 하는데 실제 서비스 에서는 일 단위로 로그를 압축하는 것이 좋다

다음과 같이 변경하고 실행시키면 프로젝트에 `log/backup` 하위에 `app.log` 라는 파일이 생성되고 콘솔창에는 어떤 로그도 남지 않게 된다.    
<img width="624" alt="스크린샷 2021-05-10 오후 6 23 49" src="https://user-images.githubusercontent.com/42570260/117645056-1ab9f400-b1c5-11eb-9699-1844812e938b.png">  

<img width="390" alt="스크린샷 2021-05-10 오후 6 24 03" src="https://user-images.githubusercontent.com/42570260/117645052-1988c700-b1c5-11eb-9b32-7169648bd450.png">    




## 4. AsyncAppender

로그를 남길 때 낮은 레이턴시와 높은 처리량을 유지하도록 하는 방법이 **비동기 처리** 방식이다. 비동기식으로 처리하는 것이 더 많이 처리할 수 있는 이유는 **순차적**으로 처리하는 동기식 처리 방식과 달리 비동기식은 **병렬적**으로 처리하기 때문이다. `logback-spring.xml` 파일 내부에 다음과 같은 태그를 추가한다.

*src/resources/logback-spring.xml*

```xml
<appender name="Async-Appender" class="ch.qos.Logback.classic.AsyncAppender">
        <appender-ref ref="FILE"/>
</appender>
```

아까 log를 파일로 만드는 appender의 이름이 FILE이기 때문에 `appender-ref` 에 `ref` 속성을 FILE로 지정

## 5. LogStash Encoder

`LogStash` 는 실시간 파이프라인 기능을 가진 오픈소스 **데이터 수집 엔진**이다. `LogStash` 는 수많이 쌓이는 로그들을 효율적으로 수집, 조회, 시각화 할 수 있는 **ELK** 중에서 **L**에 해당한다. Logback에서도 이러한 logStash에 관한 라이브러리가 있는데 `logstash-logback-encoder` 이다.

먼저 의존성 추가하기

```groovy
dependencies {
	...
	implementation group: 'net.logstash.logback', name: 'logstash-logback-encoder', version: '6.3'
	...
}
```

 

다음으로 `Encoder` 의 클래스를 로그 스테이시로 변환해 준다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="true" scanPeriod="30 seconds">
    <property name="LOG_PATH" value="./logback/log/"/>
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_PATH}app.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${LOG_PATH}backup/app-%d{yyyy-MM-dd}.log.zip</fileNamePattern>
            <maxHistory>2</maxHistory>
        </rollingPolicy>
        <encoder class="net.logstash.logback.encoder.LogstashEncoder">
        </encoder>
    </appender>

    <appender name="ASYNC" class="ch.qos.logback.classic.AsyncAppender">
        <maxFlushTime>0</maxFlushTime>
        <appender-ref ref="FILE"/>
    </appender>

    <root level="INFO">
        <appender-ref ref="ASYNC" />
    </root>
</configuration>
```

그리고 나서 서버를 실행하게 되면

<img width="787" alt="스크린샷 2021-05-10 오후 7 02 54" src="https://user-images.githubusercontent.com/42570260/117645305-68366100-b1c5-11eb-8d8c-8b12c9f8fb8c.png">

Json 형태로 로그가 기록되는 것을 알 수 있다.

## 5. SpringProfile

이러한 로그의 설정값들은 로컬 환경, 운영환경에서 다르게 적용할 수 있다. 각각의 다른 환경에서 적용할 수 있도록 `SpringProfile` 태그로 감싸준다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="true" scanPeriod="30 seconds">
    <springProfile name="local">
        <property name="LOG_PATH" value="./logback/log/"/>
        <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
            <file>${LOG_PATH}app.log</file>
            <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
                <fileNamePattern>${LOG_PATH}backup/app-%d{yyyy-MM-dd}.log.zip</fileNamePattern>
                <maxHistory>2</maxHistory>
            </rollingPolicy>
            <encoder class="net.logstash.logback.encoder.LogstashEncoder">
            </encoder>
        </appender>

        <appender name="ASYNC" class="ch.qos.logback.classic.AsyncAppender">
            <maxFlushTime>0</maxFlushTime>
            <appender-ref ref="FILE"/>
        </appender>

        <root level="INFO">
            <appender-ref ref="ASYNC"/>
        </root>
    </springProfile>
</configuration>
```
