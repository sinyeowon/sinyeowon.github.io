---
layout: "post"
title: "[Java] Programmers - Java Basics 3"
date: 2026-12-13 00:00:00 +0900
last_modified_at: 2026-12-17 22:25:00 +0900
categories: ["Programmers", "Java"]
tags: ["Java", "programmers"]
description: "[Java] This article summarizes the programmer's Java Basic 3 problem-solving process."
description_source: "excerpt"
lang: "en"
ui_lang: "ko-KR"
toc: true
permalink: "/en/posts/Java-프로그래머스-Java-기초3/"
original_url: "/posts/Java-프로그래머스-Java-기초3/"
notion_id: "4357788a-fc66-8046-bb01-ed501671c470"
notion_lang: "en"
---
### Sorting strings (2)

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/120911">https://school.programmers.co.kr/learn/courses/30/lessons/120911</a>

```java
import java.util.Arrays;

class Solution {
    public String solution(String my_string) {
        String answer = "";
        
        my_string = my_string.toLowerCase();
        char[] st = my_string.toCharArray();
        Arrays.sort(st);
        
        answer = new String(st);
        
        return answer;
    }
}
```

#### In Java, `String` is an immutable object

```java
my_string.toLowerCase();
```

→ If you write the code above, because `String` is an immutable object in Java, the existing string will not change even if you call `toLowerCase()`.

⇒ Therefore, since it returns a new string converted to lowercase letters, the return value must be saved again like the correct answer code.

### character's coordinates

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/120861">https://school.programmers.co.kr/learn/courses/30/lessons/120861</a>

```java
class Solution {
    public int[] solution(String[] keyinput, int[] board) {
        int[] answer = {0, 0};
        
        // 가로 최대
        int a = board[0]/2;
        
        // 세로 최대
        int b = board[1]/2;
        
        // 왼쪽 이동 시, 기존에 answer[0]이 양의 수라면 경계값이라도 가능 -> 숫자가 작아지는 쪽이 왼쪽이기 때문에
        
        for(String k : keyinput) {
            if(k.equals("up") && answer[1] < b) {
                answer[1]++;
            } else if(k.equals("down") && answer[1] > -b) {
                // 위 조건을 작성함으로써 첫번째 if문과 함께 answer[1]이 -b와 b 사이의 값이라는 것을 보장함
                answer[1]--;
            } else if(k.equals("left") && answer[0] > -a) {
                answer[0]--;
            } else if(k.equals("right") && answer[0] < a) {
                answer[0]++;
            }
        }
        
        return answer;
    }
}
```

#### Why you should not use absolute values

```java
class Solution {
    public int[] solution(String[] keyinput, int[] board) {
        int[] answer = {0, 0};
        
        // 가로 최대
        int a = board[0]/2;
        
        // 세로 최대
        int b = board[1]/2;
        
        for(String k : keyinput) {
            if(k.equals("up") && (Math.abs(answer[1]) < b)) {
                answer[1] += 1;
            } else if(k.equals("down") && (Math.abs(answer[1])) < b) {
                answer[1] -= 1;
            } else if(k.equals("left") && (Math.abs(answer[0])) < a) {
                answer[0] -= 1;
            } else if(k.equals("right") && (Math.abs(answer[0])) < a) {
                answer[0] += 1;
            } else {
                continue;
            }
        }
        
        return answer;
    }
}
```

If you apply `Math.abs()` to the current coordinates as in the code above, it cannot distinguish between positive and negative numbers → It cannot be determined in which direction the boundary has been reached.

<div class="notion-indent" markdown="1">

→ If `right` and the current coordinates are negative, you can move to the right even if you reach the negative boundary / On the other hand, if you are `right` and the current coordinates are positive, you cannot move further to the right once you reach the positive boundary.

</div>

⇒ I was able to see that this was not a problem that could be solved using absolute values.

**⇒ Why you don’t need to check both boundaries at the same time**

- Just because it was located on the border did not mean that all movement was impossible. → You must determine whether you are out of bounds in the direction you want to move.
