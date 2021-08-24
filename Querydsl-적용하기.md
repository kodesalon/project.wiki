# Querydsl 적용하기

1. `Querydsl` 이란?  
Querydsl 공식 레퍼런스를 보게 되면, 타입에 안전한 방식으로 HQL 쿼리를 실행하기 위한 목적으로 만들어진 오픈 소스


1. `Querydsl` 을 사용했을 때 얻을 수 있는 장점  
`JPQL` 을 사용하여 개발을 하게 되면 `SQL` 을 직접 실행할 때 쿼리의 문제점을 발견할 수 있게 된다. 띄어쓰기, 오타, SQL 문법 에러와 같은 문제점들을 컴파일 단에서 잡아줄 수 있는 장점이 있기 때문에 사용했다.

2. `Querydsl` 적용하기  
의존성 주입  
*build.gradle*

```groovy
plugins {
		...
    id "com.ewerk.gradle.plugins.querydsl" version "1.0.10"
		...
}

...

dependencies {
    implementation 'com.querydsl:querydsl-jpa'
}

...

def querydslDir = "$buildDir/generated/querydsl"

querydsl {
    jpa = true
    querydslSourcesDir = querydslDir
}

sourceSets {
    main.java.srcDir querydslDir
}

configurations {
    querydsl.extendsFrom compileClasspath
}

compileQuerydsl {
    options.annotationProcessorPath = configurations.querydsl
}

```
Querydsl을 사용하기 위해서는 먼저 `plugin` 과 `dependencies` 에 querydsl과 관련된 의존성을 추가해준다. 아래 하위 코드는 Querydsl을 컴파일 했을 때 나오는 클래스의 결과물들의 경로를 지정하는 groovy 코드이다. Querydsl을 컴파일 해서 나온 결과물들은 빌드할 때마다 변경이 일어나기 때문에 git과 같은 형상관리 툴로 관리하는 것은 비효율적이다. 따라서 해당 경로는  `.gitignore` 로 설정해 주어야 한다. intellij 에서는 build 하위에 있는 폴더는 gitignore로 설정하기 때문에 build 하위의 `genereted/querydsl` 경로에 querydsl 컴파일한 결과물을 저장하도록 설정한다.

Querydsl 컴파일 하기  
<img width="605" alt="스크린샷 2021-08-24 오후 8 11 49" src="https://user-images.githubusercontent.com/42570260/130606892-5f2c825f-fb3a-4032-bba9-d91f1c84231b.png">  
`Intellij` 오른 쪽 상단에 gradle 버튼을 누르게 되면 `other` 하위에 `compileQuerydsl` 버튼을 클릭하게 되면 Querydsl을 컴파일하게 되고 `build/generated/querydsl` 경로에 `@Entity` 애노테이션이 붙은 클래스의 이름 앞에 Q가 붙은 클래스들이 생성된다.


*QMember.java*
```java
@Generated("com.querydsl.codegen.EntitySerializer")
public class QMember extends EntityPathBase<Member> {
		...
		...
}
```
JPAQueryFactory 빈으로 등록하기  
*QuerydslConfig.java*

```java
import com.querydsl.jpa.impl.JPAQueryFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import javax.persistence.EntityManager;

@Configuration
public class QuerydslConfig {

    @Bean
    public JPAQueryFactory jpaQueryFactory(final EntityManager entityManager) {
        return new JPAQueryFactory(entityManager);
    }
}
```

설정 관련 패키지 하위에 JpaQueryFactory를 Bean으로 등록해주고 EntityManager를 주입받아서 JPAQueryFactory를 생성하는 것으로 Bean을 등록해준다. 한 가지 더 해야할 일은 운영 환경 뿐만 아니라 테스트 환경에서 `@DataJpaTest` 로 `JpaRepository` 를 테스트 하는 환경에서는 `@SpringBootTest` 처럼 Bean을 다 띄우고 테스트를 하는 것이 아니기 때문에 테스트 환경에서도 추가하여 Repository를 테스트 하는 곳에 전부 Import해 주어야 한다.

*QeurydslTestConfiguration.java*

```java
import com.querydsl.jpa.impl.JPAQueryFactory;
import org.springframework.boot.test.context.TestConfiguration;
import org.springframework.context.annotation.Bean;

import javax.persistence.EntityManager;

@TestConfiguration
public class QuerydslTestConfiguration {
    @Bean
    public JPAQueryFactory jpaQueryFactory(final EntityManager entityManager) {
        return new JPAQueryFactory(entityManager);
    }
}
```

*MemberRepositoryTest.java*

```java
@DataJpaTest
@Import(QuerydslTestConfiguration.class)
class MemberRepositoryTest {
	...
	...
}
```
*BoardRepositoryTest.java*

```java
@DataJpaTest
@Import(QuerydslTestConfiguration.class)
class BoardRepositoryTest {
	...
	...
}
```

JPQL 전환

JPQL Query를 사용하는 방식을 QueryDsl로 전환하기 위해서는 먼저 `JpaRepository`를 Custuom한 인터페이스를 만들고 이를 상속받는 구현체를 만들어서 사용하여아한다. Custom한 인터페이스의 이름은 원하는 방식으로 지어도 상관 없지만, 구현체는 `repository` 뒤에 반드시 `impl`을 붙여줘야 한다. 기존에 custom한 인터페이스를 만들고 jpa를 활용하여 구현했던 코드는 다음과 같다

*BoardRepositoryCustom.java*
```java
import com.project.kodesalon.domain.board.Board;

import java.util.List;
import java.util.Optional;

public interface BoardRepositoryCustom {

    List<Board> selectBoards(final Long lastBoardId, final int size);

    List<Board> selectMyBoards(final Long memberId, final Long lastBoardId, final int size);
}
```
*BoardRepositoryImpl.java*

```java

import com.project.kodesalon.domain.board.Board;

import javax.persistence.EntityManager;
import java.util.List;

public class BoardRepositoryImpl implements BoardRepositoryCustom {

    private static final int CHECK_NEXT_BOARD = 1;

    private final EntityManager entityManager;

    public BoardRepositoryImpl(final EntityManager entityManager) {
        this.entityManager = entityManager;
    }

    @Override
    public List<Board> selectBoards(final Long lastBoardId, final int size) {
        String query = "select distinct b from Board b left outer join fetch b.images " +
                "where b.id < :lastBoardId and b.deleted = false order by b.id desc";

        return entityManager.createQuery(query, Board.class)
                .setParameter("lastBoardId", lastBoardId)
                .setMaxResults(size + CHECK_NEXT_BOARD)
                .getResultList();
    }

    @Override
    public List<Board> selectMyBoards(final Long memberId, final Long lastBoardId, final int size) {
        String query = "select distinct b from Board b left outer join fetch b.images " +
                "where b.id < :lastBoardId and b.writer.id = :memberId order by b.id desc";

        return entityManager.createQuery(query, Board.class)
                .setParameter("lastBoardId", lastBoardId)
                .setParameter("memberId", memberId)
                .setMaxResults(size + CHECK_NEXT_BOARD)
                .getResultList();
    }
}
```

*BoardRepository.java*

```java
public interface BoardRepository extends JpaRepository<Board, Long>, BoardRepositoryCustom {

    @Modifying(flushAutomatically = true)
    @Query("update Board b set b.deleted = true where b.writer.id = :memberId and b.deleted = false")
    void deleteBoardByMemberId(@Param("memberId") final Long memberId);

    @Query("select b from Board b join fetch b.writer left outer join b.images where b.id = :boardId")
    Optional<Board> selectBoardById(@Param("boardId") final Long boardId);
}

```
`EntityManaber` 를 활용해서 JPQL을 이용했던 로직은 다음과 같았다. `Query` 를 String으로 작성했기 때문에 실행하지 않고는 쿼리가 문제가 있는 지, 오타는 없는지 검증하기가 어렵다. 먼저 BoardRepository에 있는 `JPQL`을 `Querydsl`  로 전환한다.

*BoardRepositoryImpl.java*
```java
import com.project.kodesalon.domain.board.Board;
import com.querydsl.jpa.impl.JPAQueryFactory;

import java.util.List;
import java.util.Optional;

import static com.project.kodesalon.domain.board.QBoard.board;

public class BoardRepositoryImpl implements BoardRepositoryCustom {

    private static final int CHECK_NEXT_BOARD = 1;

    private final JPAQueryFactory jpaQueryFactory;

    public BoardRepositoryImpl(final JPAQueryFactory jpaQueryFactory) {
        this.jpaQueryFactory = jpaQueryFactory;
    }

    @Override
    public List<Board> selectBoards(final Long lastBoardId, final int size) {
        return jpaQueryFactory.selectDistinct(board)
                .from(board)
                .leftJoin(board.images).fetchJoin()
                .where(board.id.lt(lastBoardId))
                .orderBy(board.id.desc())
                .limit(size + CHECK_NEXT_BOARD)
                .fetch();
    }

    @Override
    public List<Board> selectMyBoards(final Long memberId, final Long lastBoardId, final int size) {
        return jpaQueryFactory.selectDistinct(board)
                .from(board)
                .leftJoin(board.images).fetchJoin()
                .where(
                        board.id.lt(lastBoardId),
                        board.writer.id.eq(memberId)
                )
                .orderBy(board.id.desc())
                .limit(size + CHECK_NEXT_BOARD)
                .fetch();
    }
}
```

이전에 Bean으로 등록해 두었던 `JPAQueryFactory` 를 생성자를 통해 의존성을 주입받는다. 이전의 String으로 작성된 쿼리를 메서드를 통해 구현하는 과정이다. 여기서 `select`메서드와 `from`에 있는 board는 QBoard의 static 메서드를 사용한 것이다. querydsl을 컴파일하면 나오는 QBoard의 메서드를 통해 QBoard 객체를 생성해서 다음과 같이 `Querydsl`로 전환한다. 기존에 `JpaRepository` 안에 있는 JPQL도 함께 변경하게 되면 다음과 같다. `JpaRepository` 안에 있는 코드를 Custom Interface로 옮기고 이를 구현하면 된다.

*BoardRepositoryCustom.java*

```java
import com.project.kodesalon.domain.board.Board;

import java.util.List;
import java.util.Optional;

public interface BoardRepositoryCustom {

    List<Board> selectBoards(final Long lastBoardId, final int size);

    List<Board> selectMyBoards(final Long memberId, final Long lastBoardId, final int size);

    void deleteBoardByMemberId(final Long memberId);

    Optional<Board> selectBoardById(final Long boardId);
}
```

*BoardRepositoryImpl.java*
```java
import com.project.kodesalon.domain.board.Board;
import com.querydsl.jpa.impl.JPAQueryFactory;

import java.util.List;
import java.util.Optional;

import static com.project.kodesalon.domain.board.QBoard.board;

public class BoardRepositoryImpl implements BoardRepositoryCustom {

    private static final int CHECK_NEXT_BOARD = 1;
    
    private final JPAQueryFactory jpaQueryFactory;

    public BoardRepositoryImpl(final JPAQueryFactory jpaQueryFactory) {
        this.jpaQueryFactory = jpaQueryFactory;
    }

    @Override
    public List<Board> selectBoards(final Long lastBoardId, final int size) {
        return jpaQueryFactory.selectDistinct(board)
                .from(board)
                .leftJoin(board.images).fetchJoin()
                .where(board.id.lt(lastBoardId))
                .orderBy(board.id.desc())
                .limit(size + CHECK_NEXT_BOARD)
                .fetch();
    }

    @Override
    public List<Board> selectMyBoards(final Long memberId, final Long lastBoardId, final int size) {
        return jpaQueryFactory.selectDistinct(board)
                .from(board)
                .leftJoin(board.images).fetchJoin()
                .where(
                        board.id.lt(lastBoardId),
                        board.writer.id.eq(memberId)
                )
                .orderBy(board.id.desc())
                .limit(size + CHECK_NEXT_BOARD)
                .fetch();
    }

    @Override
    public void deleteBoardByMemberId(final Long memberId) {
        jpaQueryFactory.update(board)
                .set(board.deleted, true)
                .where(board.writer.id.eq(memberId))
                .execute();
    }

    @Override
    public Optional<Board> selectBoardById(final Long boardId) {
        return Optional.ofNullable(jpaQueryFactory
                .select(board)
                .from(board)
                .where(board.id.eq(boardId))
                .fetchOne());
    }
}

```
## 참조
[실전! Querydsl - 인프런 | 강의](https://www.inflearn.com/course/Querydsl-%EC%8B%A4%EC%A0%84/dashboard)  
[QueryDSL 슬라이싱 테스트(@DataJpaTest) / Test Bean 등록](https://jyami.tistory.com/124)
