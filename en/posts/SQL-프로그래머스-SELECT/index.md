---
layout: "post"
title: "[SQL] Programmers - SELECT"
date: 2026-12-12 00:00:00 +0900
last_modified_at: 2026-12-13 01:50:00 +0900
categories: ["Programmers", "SQL"]
tags: ["SQL", "programmers"]
description: "[SQL] This article summarizes the process of solving the programmer's SELECT problem."
description_source: "excerpt"
lang: "en"
ui_lang: "ko-KR"
toc: true
permalink: "/en/posts/SQL-프로그래머스-SELECT/"
original_url: "/posts/SQL-프로그래머스-SELECT/"
notion_id: "4347788a-fc66-80ca-9427-e887ae75e797"
notion_lang: "en"
---
### Classifying E. coli according to size 2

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

#### What is NTILE()?

A window function that divides sorted data into a specified number of groups as evenly as possible.

The above answer code is an example of using `NTILE()` in combination with `CASE WHEN`.

- caution
    - Do not use commas between `CASE WHEN`.

    - `CASE` must end with `END`.

    - The sorting inside `OVER()` and the last `ORDER BY` have different roles.

    - If the number of data is not divisible by the number of groups, one more row is assigned starting from the previous group.
        ![image](/assets/img/notion/SQL-프로그래머스-SELECT/01-dd096cd0d7.png)

    - Even if the values ​​are the same, they can be assigned to different groups. In the above problem, it was guaranteed that this would not be the case.

### Finding endangered E. coli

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

#### What is WITH?

A grammar that names the result of a query and uses it like a temporary table within a single SQL statement.
→ It is called CTE (Common Table Expression)

```sql
WITH HIGH_SCORE AS (
    SELECT ID, NAME, SCORE
    FROM STUDENT
    WHERE SCORE >= 80
)

SELECT *
FROM HIGH_SCORE;
```

#### What is WITH RECURSIVE?

Unlike general `WITH`, a grammar that allows you to repeatedly search data while referring to your own results.

- Mainly used when searching hierarchical data with parent-child relationships.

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
