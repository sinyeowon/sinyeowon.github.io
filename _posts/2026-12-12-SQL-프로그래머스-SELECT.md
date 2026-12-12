---
title: "[SQL] 프로그래머스 - SELECT"
date: 2026-12-12 00:00:00 +0900
last_modified_at: 2026-12-13 01:50:00 +0900
categories: ["Programmers", "SQL"]
tags: ["SQL", "programmers"]
description: "[SQL] 프로그래머스 SELECT 문제 풀이 과정을 정리한 글입니다."
description_source: "manual"
english_url: "/en/posts/SQL-프로그래머스-SELECT/"
notion_id: "4347788a-fc66-80ca-9427-e887ae75e797"
notion_lang: "ko"
---
### 대장균의 크기에 따라 분류하기 2

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/301649">https://school.programmers.co.kr/learn/courses/30/lessons/301649</a>

```sql
SELECT ID,
	CASE NTILE(4) OVER (ORDER BY SIZE_OF_COLONY DESC)
			WHEN 1 THEN 'CRITICAL'
			WHEN 2 THEN 'HIGH'
			WHEN 3 THEN 'MEDIUM'
			WHEN 4 THEN 'LOW'
	END AS COLONY_NAME
FROM ECOLI_DATA
ORDER BY ID ASC
```

#### NTILE()이란

정렬된 데이터를 지정한 개수의 그룹으로 최대한 균등하게 나누는 윈도우 함수

위 정답 코드는 `CASE WHEN`과 결합하여 `NTILE()`를 사용한 예시이다.

- 주의사항
    - `CASE WHEN` 사이에는 쉼표를 사용하지 않는다.

    - `CASE`는 반드시 `END`로 마무리한다.

    - `OVER()` 내부의 정렬과 마지막 `ORDER BY`는 역할이 다르다.

    - 데이터 개수가 그룹 수로 나누어떨어지지 않으면 앞쪽 그룹부터 한 행씩 더 배정한다.
        ![image](/assets/img/notion/SQL-프로그래머스-SELECT/01-dd096cd0d7.png)

    - 값이 같더라도 서로 다른 그룹에 배정될 수 있다. 위 문제에서는 그런 경우가 없다고 보장했다.

### 멸종위기의 대장균 찾기

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/301651">https://school.programmers.co.kr/learn/courses/30/lessons/301651</a>

```sql
WITH RECURSIVE CTE AS (
    -- 1세대
    SELECT ID, PARENT_ID, 1 AS GENERATION
    FROM ECOLI_DATA
    WHERE PARENT_ID IS NULL
    
    UNION ALL
    
    -- 다음 세대 찾기
    SELECT a.ID, a.PARENT_ID, b.GENERATION + 1
    FROM ECOLI_DATA a
    JOIN CTE b ON a.PARENT_ID = b.ID
)

SELECT COUNT(*) AS COUNT, a.GENERATION
FROM CTE a
LEFT JOIN ECOLI_DATA b ON a.ID = b.PARENT_ID
WHERE b.ID IS NULL
GROUP BY a.GENERATION
ORDER BY a.GENERATION
```

#### WITH란

쿼리의 결과에 이름을 붙여 하나의 SQL문 안에서 임시 테이블처럼 사용하는 문법
→ CTE(Common Table Expression)라고 함

```sql
WITH HIGH_SCORE AS (
    SELECT ID, NAME, SCORE
    FROM STUDENT
    WHERE SCORE >= 80
)

SELECT *
FROM HIGH_SCORE;
```

#### WITH RECURSIVE란

일반 `WITH`와 달리 자기 자신의 결과를 참조하면서 반복적으로 데이터를 조회할 수 있는 문법

- 주로 부모와 자식 관계가 있는 계층형 데이터를 조회할 때 사용함

    ```sql
    WITH RECURSIVE 이름 AS (
        -- 초기 쿼리
        SELECT ...

        UNION ALL

        -- 재귀 쿼리
        SELECT ...
        FROM 이름
        ...
    )

    SELECT *
    FROM 이름;
    ```
