# Paging 성능 개선하기

## 1. `Paging`이란?

DB에 저장된 `Entity`를 `Page` 단위로 쪼개서 조회하는 것이다. 

예를 들어, 흔히 볼 수 있는 웹 사이트 중에서 1000개의 게시물이 존재하는 경우, 전체 게시물을 조회할 때 한 꺼번에 모두 조회하는 것이 아니라 Page 단위로 쪼개서 10개의 게시물을 100개의 page로 쪼개서 클라이언트에서 서버에 게시물을 요청할 때 page 번호로 요청을 하게 되면 Page 단위로 쪼개진 게시물만 클라이언트에 전송하는 개념이다.

## 2. JPA를 활용한 `Paging` 처리

```java
@RestController
@RequestMapping(value = "/api/v1/boards")
public class BoardController {
		...
    @GetMapping
    public ResponseEntity<Page<BoardSelectResponse>> selectBoards(@PageableDefault(sort = "id", direction = Sort.Direction.DESC) final Pageable pageable) {
        Page<BoardSelectResponse> boardSelectMultiResponse = boardService.selectBoards(pageable);
        return ResponseEntity.ok().body(boardSelectMultiResponse);
    }
}
```

전체 게시물을 조회할 때, `@PageableDefaut` 어노테이션을 활용하여 정렬 기준, 페이지 번호를 클라이언트로부터 입력 받아서 원하는 페이지 번호를 `Pageable` interface를 통해서 `BoardService` 라는 클래스에 요청할 수 있다.

```java

public class BoardService {
		...
    @Transactional(readOnly = true)
    public Page<BoardSelectResponse> selectBoards(Pageable pageable) {
        Page<Board> boards = boardRepository.findAll(pageable);
        return boards.map(board ->
                new BoardSelectResponse(board.getTitle(), board.getContent(), board.getCreatedDateTime(), board.getWriter().getId(), board.getWriter().getAlias()));
    }
		...
}
```

`BoardController` 에서 받은 `Pageable` 을 통해 JpaRepository를 상속받은 `boardRepository` 에 `findAll` 메서드를 통해 전달하게 되면 `Page` 타입으로 클라이언트로 부터 요청받은 page 번호를 통해 Paging 처리 된 게시물을 클라이언트에 응답하도록 구현할 수 있다.

## 3. JPA에서 `Paging` 의 문제점

- N + 1 문제

    `Board` 엔티티는 현재 `Member` 엔티티와 1 : N 관계를 가지고 있고 JPA 설정을 지연 로딩으로 두고 있다.

    ```java
    @Entity
    public class Board {
    		...
    		@ManyToOne(fetch = FetchType.LAZY)
        @JoinColumn(name = "member_id", nullable = false)
        private Member writer;
    		...
    }
    ```

    `Board` 엔티티를 조회하게 되면 클라이언트에 작성자의 `식별자` 값만 전달하는 것이 아니라 작성자의 ID인 `별명` 을 함께 응답해야하는 요구 사항이 있었다. 원래 JPA 에서는 지연로딩된 객체를 식별자만 가진 `Proxy` 객체를 만들어서 사용하는데, 식별자가 아닌 다른 필드에 접근하게 될 경우 `Member` 테이블에서 다시 조회해서 와야 하기 때문에 `N+1` 문제가 발생하게 된다. 실제로 Board를 조회하는 게시물 이후에 해당 작성자를 다시 조회해 오는 쿼리를 난리는 부분을 확인할 수 있다.

    ```sql
    Hibernate: 
        select
            member0_.member_id as member_i1_1_0_,
            member0_.created_date as created_2_1_0_,
            member0_.deleted_date as deleted_3_1_0_,
            member0_.last_modified_date as last_mod4_1_0_,
            member0_.alias as alias5_1_0_,
            member0_.deleted as deleted6_1_0_,
            member0_.email as email7_1_0_,
            member0_.name as name8_1_0_,
            member0_.password as password9_1_0_,
            member0_.phone as phone10_1_0_ 
        from
            member member0_ 
        where
            member0_.member_id=? 
            and (
                member0_.deleted = 'false'
            )
    Hibernate: 
        select
            member0_.member_id as member_i1_1_0_,
            member0_.created_date as created_2_1_0_,
            member0_.deleted_date as deleted_3_1_0_,
            member0_.last_modified_date as last_mod4_1_0_,
            member0_.alias as alias5_1_0_,
            member0_.deleted as deleted6_1_0_,
            member0_.email as email7_1_0_,
            member0_.name as name8_1_0_,
            member0_.password as password9_1_0_,
            member0_.phone as phone10_1_0_ 
        from
            member member0_ 
        where
            member0_.member_id=? 
            and (
                member0_.deleted = 'false'
            )
    ```

- 불필요한 쿼리

    `Board` 엔티티를 조회할 떄, 전체 게시물의 Count를 조회해 오는 쿼리를 난리는 모습을 확인할 수 있다. Page의 단위로 나눌 때 전체 게시물의 양을 나누어야 할 때 사용하는 쿼리라고 생각할 수 있지만 전체 게시물을 요청하는 양이 많아질 경우 불필요하게 쿼리를 사용한다는 생각을 가지게 되었다.

    ```sql
    Hibernate: 
        select
            count(board0_.board_id) as col_0_0_ 
        from
            board board0_ 
        where
            (
                board0_.deleted = 'false'
            )
    ```

- 성능

    Paging 방식을 개선해야하는 가장 큰 문제인데, JPA를 활용해서 전체 조회를 하게 될 경우 JPA에서 보내는 쿼리 때문에 조회해야할 page가 커지면 커질 수 록 쿼리의 속도가 증가하는 문제점을 가지게 된다. 이후에 다른 방식으로 개선하면서 Page 처리를 하는 쿼리와 비교해 볼 것이다.

    ```sql
    Hibernate: 
        select
            board0_.board_id as board_id1_0_,
            board0_.content as content2_0_,
            board0_.created_date_time as created_3_0_,
            board0_.deleted as deleted4_0_,
            board0_.title as title5_0_,
            board0_.member_id as member_i6_0_ 
        from
            board board0_ 
        where
            (
                board0_.deleted = 'false'
            ) 
        order by
            board0_.board_id desc limit ?,
            ?
    ```

## 4. 더 보기 방식으로 개선

`더 보기 방식` 이란 마지막 으로 조회한 `Board` 엔티티의 식별자 값을 보내서 SQL의 `where` 절에 index를 태워서 쿼리 속도를 개선하는 방식이다. 이를 위해 `MySQL` 로컬 서버에 임시 게시물을 15만 건을 생성하여 조회 성능을 테스트해 보았다.

*기존* *페이징 방식의 쿼리 (0번째 부터 10개 조회)*

```sql
SELECT *
FROM board as b
WHERE b.deleted = false
ORDER BY board_id desc
LIMIT 10;
```

위와 같은 방식으로 Board 의 식별자를 기준으로 내림차순으로 정렬한 쿼리를 중 10개의 데이터를 조회할 경우 0.00042 sec의 Duration Time 이 걸리게 된다.

<img width="883" alt="스크린샷 2021-07-15 오전 12 56 02" src="https://user-images.githubusercontent.com/42570260/125658820-95aff4bc-0fc0-49a6-bdd5-bd2f7e85554e.png">

*기존* *페이징 방식의 쿼리 (100000번째 부터 10개 조회)*

```sql
SELECT *
FROM board as b
WHERE b.deleted = false
ORDER BY board_id desc
LIMIT 100000, 10;
```

하지만 100000번째 부터 10개를 조회할 경우 Duration Time은 비약적으로 늘어나게 된다.

<img width="889" alt="스크린샷 2021-07-15 오전 12 59 14" src="https://user-images.githubusercontent.com/42570260/125658964-d7cff60e-716d-4a16-b67b-b4ac24ab7c66.png">

앞의 쿼리와 비교했을 때 100배 이상의 Duration Time을 가지게 된다. 이유가 무엇일까?

<img width="166" alt="스크린샷 2021-07-15 오전 1 00 39" src="https://user-images.githubusercontent.com/42570260/125659073-b83c1fe9-bfe0-4e1c-bb37-2a0bc87ebf32.png">

해당 쿼리의 Execution Plan을 보게 되면 100000째 쿼리까지 `Full Index Scan` 을 하여 조회하고 정렬하는 작업을 거치게 된다. 즉, page 번호가 늘어날 수록 쿼리의 속도는 비약적으로 상승하게 된다.

이를 개선하기 위해서는 `where` 절에 index로 되어있는 식별자인 `board_id` 를 태워서 조회 성능을 개선할 수 있다.

*더보기* *방식의 쿼리 (0번째 부터 10개 조회)*

```sql
SELECT *
FROM board as b
WHERE b.board_id > 0
AND b.deleted = false
ORDER BY board_id desc
LIMIT 10;
```

*더보기* *방식의 쿼리 (100000번째 부터 10개 조회)*

```sql
SELECT *
FROM board as b
WHERE b.board_id > 100000
AND b.deleted = false
ORDER BY board_id desc
LIMIT 10;
```

<img width="887" alt="스크린샷 2021-07-15 오전 1 06 59" src="https://user-images.githubusercontent.com/42570260/125659164-2185e547-9d3b-4a6f-8641-6fbc0beaf850.png">

몇 번째에서 조회를 하던 간에 쿼리의 속도가 별로 차이가 나지 않으며 오히려 100000번째에서 10개를 조회해오는 쿼리 속도가 더 빠른 것을 확인할 수 있다.

<img width="183" alt="스크린샷 2021-07-15 오전 1 08 43" src="https://user-images.githubusercontent.com/42570260/125659222-5a5b31b4-5431-4837-b569-3adb2542963f.png">


해당 쿼리의 Execution Plan을 확인하게 되면 기본키인 식별자가 `Index Range Scan` 을 했기 때문에 조회 속도를 현저하게 줄일 수 있었다.

## 5. Join Fetch

Board 엔티티가 여러 번의 쿼리를 난리는 문제를 해결하기 위해서는 Join 쿼리를 통해 `Board` 엔티티 전체 조회시 작성자의 정보도 함께 조회하여 1번의 쿼리만을 난리면서 이러한 문제를 해결할 수 있다.

```sql
SELECT *
FROM board as b
INNER JOIN member as m
on b.member_id = m.member_id
WHERE b.board_id > 0
AND b.deleted = false
ORDER BY board_id desc
LIMIT 10;
```

이러한 방식으로 Join 쿼리를 함께 난리게 되면 2번의 쿼리를 통해 작성자를 조회하지 않아도 1번의 쿼리를 통해 이를 개선할 수 있다.

이러한 쿼리를 적용한 JPQL을 사용하여 `BoardRepository`에  `@Query` 어노테이션을 통해 이러한 문제를 개선할 수 있다.

```java
@Repository
public interface BoardRepository extends JpaRepository<Board, Long> {

		...
    @Query("select b from Board b join fetch b.writer where b.id > :lastBoardId and b.deleted = false order by b.id desc")
    List<Board> findTop10Boards(@Param("lastBoardId") Long lastBoardId);
}
```

JPQL에서는 `limit` 을 사용할 수 없고 메서드 앞에 `findTop10` 을 붙여주게 되면 자동으로 10개의 게시물만 조회할 수 있도록 쿼리를 구현할 수 있다. 또한, `join fetch` 를 통해 `inner join` 으로 작성자를 조인하여 게시물을 조회하는 쿼리를 날릴 수 있다. 실제로 동작하는 쿼리를 보기 위해서 `JpaRepositoryTest` 에 테스트 코드를 작성하여 쿼리를 확인한다.

```java
@DataJpaTest
public class BoardRepositoryTest {
		...

		@Test
    @DisplayName("마지막 게시물 번호를 입력받아 이후의 10개의 게시물과 작성자의 정보를 조인하여 반환한다.")
    void findTop10Boards() {
        PersistenceUnitUtil persistenceUnitUtil = entityManagerFactory.getPersistenceUnitUtil();

        for (int i = 0; i < 3; i++) {
            Board board = new Board("게시물 제목", "게시물 내용", member, LocalDateTime.now());
            boardRepository.save(board);
        }

        List<Board> boards = boardRepository.findTop10Boards(1L);

        softly.then(boards.size()).isEqualTo(3);
        boards.forEach(b -> {
            softly.then(persistenceUnitUtil.isLoaded(b.getWriter())).isTrue();
        });
        softly.assertAll();
    }
}
```

```sql
Hibernate:
select
        board0_.board_id as board_id1_0_0_,
        member1_.member_id as member_i1_1_1_,
        board0_.content as content2_0_0_,
        board0_.created_date_time as created_3_0_0_,
        board0_.deleted as deleted4_0_0_,
        board0_.title as title5_0_0_,
        board0_.member_id as member_i6_0_0_,
        member1_.created_date as created_2_1_1_,
        member1_.deleted_date as deleted_3_1_1_,
        member1_.last_modified_date as last_mod4_1_1_,
        member1_.alias as alias5_1_1_,
        member1_.deleted as deleted6_1_1_,
        member1_.email as email7_1_1_,
        member1_.name as name8_1_1_,
        member1_.password as password9_1_1_,
        member1_.phone as phone10_1_1_ 
    from
        board board0_ 
    inner join
        member member1_ 
            on board0_.member_id=member1_.member_id 
    where
        (
            board0_.deleted = 'false'
        ) 
        and board0_.board_id>? 
        and board0_.deleted=0 
    order by
        board0_.board_id desc
```

이러한 과정을 통해 불필요한 쿼리, N + 1 문제, 쿼리 성능 향상을 이룰 수 있었다.

## 참조

[1. 페이징 성능 개선하기 - No Offset 사용하기](https://jojoldu.tistory.com/528)
