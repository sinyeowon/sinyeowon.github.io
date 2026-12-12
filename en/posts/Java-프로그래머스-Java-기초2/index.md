---
layout: "post"
title: "[Java] Programmers - Java Basics 2"
date: 2026-11-28 00:00:00 +0900
last_modified_at: 2026-12-12 23:59:00 +0900
categories: ["Programmers", "Java"]
tags: ["Java", "programmers"]
description: "[Java] This article summarizes the programmer's Java Basics 2 problem solving process."
description_source: "excerpt"
lang: "en"
ui_lang: "ko-KR"
toc: true
permalink: "/en/posts/Java-프로그래머스-Java-기초2/"
original_url: "/posts/Java-프로그래머스-Java-기초2/"
notion_id: "4267788a-fc66-80ac-b98f-fe6ea1a2165a"
notion_lang: "en"
---
### Number of ways to divide beads

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/120840">https://school.programmers.co.kr/learn/courses/30/lessons/120840</a>

```java
class Solution {
    public int solution(int balls, int share) {
        long answer = 1;
        
        for(int i=1; i<=share; i++) {
            answer = answer * (balls-i+1)/i;
        }
        
        return (int) answer;
    }
}
```

- Overflow occurred<br>
    The final result will be in the int range, but during calculation the multiplication result may exceed the `int` range.

→ Therefore, when calculating, use `long`, and at the end, it is converted to `(int)` and returned.

### throw a ball

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/120843">https://school.programmers.co.kr/learn/courses/30/lessons/120843</a>

#### wrong approach

At first, we tried to distinguish between when the length of the array was odd and when it was even → If it was odd, then at each array repetition it was odd, even, odd, etc. Because the value comes out, and if it is an even number, an odd value always comes out.

In addition, in cases where the ball goes beyond the end of the array, we tried to find the remainder and handle it separately.

#### Correct answer inference process

Converting the problem to an array index perspective → skipping one person increases the index by 2

Find a rule by listing values ​​directly → If you assume there is no end to the array, you will see a formula like `(k-1) * 2`

Solving the problem of exceeding the range of the array → Since we assumed that there was no end to the array, this time we were able to find the rule `(k-1) * 2 % numbers.length` by calculating the length of the array.

```java
class Solution {
    public int solution(int[] numbers, int k) {
        int answer = 0;
        
        answer = numbers[(k-1)*2 % numbers.length];
        
        return answer;
    }
}
```

<div class="notion-callout" markdown="1">

<div class="notion-callout-heading">
<span class="notion-callout-icon">💡</span>
</div>

The process of converting the problem behavior into a programming operation and directly listing small input values ​​to find common rules is important!

</div>

### Rotate Array

<a class="notion-mention" href="http://school.programmers.co.kr/learn/courses/30/lessons/120844">http://school.programmers.co.kr/learn/courses/30/lessons/120844</a>

- my code

    ```java
    class Solution {
        public int[] solution(int[] numbers, String direction) {
            int temp = 0;

            if(direction.equals("right")) {
                for(int i=numbers.length-2; i>=0; i--) {
                    temp = numbers[i+1];
                    numbers[i+1] = numbers[i];
                    numbers[i] = temp;
                }
            } else {
                for(int i=1; i<=numbers.length-1; i++) {
                    temp = numbers[i-1];
                    numbers[i-1] = numbers[i];
                    numbers[i] = temp;
                }
            }

            return numbers;
        }
    }
    ```

    → A method of exchanging from the back to move the last element to the front (right rotation) / A method of exchanging from the front to move the first element to the back

- someone else's code

    ```java
    class Solution {
        public int[] solution(int[] numbers, String direction) {

            int length = numbers.length;
            int[] answer = new int[length];

            int direct = "right".equals(direction) ? 1 : -1;

            for (int i = 0; i < length; i++)
                answer[i] = numbers[(i - direct + length) % length];

            return answer;
        }
    }
    ```

    I thought I wanted to solve it using the `%` formula like the previous problem, but there was someone who solved the problem using it.

    You can use the newly obtained direct in the answer array to enter the number shifted left/right. ← The reason for using `+ length` is to prevent negative numbers from occurring.

### Create maximum value(1)

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/120847">https://school.programmers.co.kr/learn/courses/30/lessons/120847</a>

#### Convert primitive array `int[]` to modifiable `ArrayList<Integer>`

```java
List<Integer> list = Arrays.stream(numbers)
                           .boxed()
                           .collect(Collectors.toCollection(ArrayList::new));
```

→ Convert `int[]` basic type array to `IntStream` basic type stream, `.boxed()` to `Stream<Integer>` object stream, and then `.collect(...)` to a modifiable list `ArrayList<Integer>`.

- `Arrays.steam(numbers)`<br>
    Stream is a function that allows data to be processed sequentially → a channel for processing data rather than a data structure for storing data.

    Streams allow you to perform operations such as filtering, sorting, transforming, and aggregating without the `for` statement.

    ```java
    Arrays.stream(numbers).sum();   // 17
    Arrays.stream(numbers).count(); // 4
    Arrays.stream(numbers).max();   // OptionalInt[8]
    ```

- `.boxed()`<br>
    In Java, generics cannot use base types → `List<int> list` is not possible

    Method to perform boxing on all primitive elements of a stream

    <div class="notion-callout" markdown="1">

    <div class="notion-callout-heading">
    <span class="notion-callout-icon">💡</span>
    </div>

    Java's generics can only use reference types in `<>`, and cannot use base types.
    → When using a basic type, it must be **converted to a wrapper class** (**Boxing**)

    <div class="notion-indent" markdown="1">

    - `int` → `Integer`

    - `double` → `Double`

    - `char` → `Character`

    - `boolean` → `Boolean`

    </div>

    </div>

    → Method to convert the basic type `int` to a `Integer` object that can be used in generics.

    <div class="notion-callout" markdown="1">

    <div class="notion-callout-heading">
    <span class="notion-callout-icon">💡</span>
    </div>

    Conversely, converting from a wrapper class to a base type is called **unboxing**.

    ```java
    int a = 10;
    Integer b = Integer.valueOf(a); // Boxing
    ```

    </div>

- `.collect()`<br>
    The final operation that collects data processed from the stream and creates the desired result.

    Since the stream itself is not a data structure that stores data, data must be collected to use it as a list.

- `Collectors.toCollection()`<br>
    A method that specifies which collection to gather data into.

    ```java
    Collectors.toCollection(ArrayList::new)
    ```

    → Means to collect data in ArrayList

    <div class="notion-callout" markdown="1">

    <div class="notion-callout-heading">
    <span class="notion-callout-icon">💡</span>
    </div>

    Additionally, there is a simple way to convert.

    ```java
    List<Integer> list = Arrays.stream(numbers)
    .boxed()
    .toList();
    ```

    However, in the case of the following conversion method, it cannot be used in this problem because the list cannot be modified afterwards.

    </div>

### remove vowels

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/120849">https://school.programmers.co.kr/learn/courses/30/lessons/120849</a>

```java
class Solution {
    public String solution(String my_string) {
        String answer = my_string.replaceAll("[aeiou]", "");
        
        return answer;
    }
}
```

#### Difference between `replace()` and `replaceAll()`

- replace() → Find and change specific characters or strings as is

- replaceAll() → Change string that matches a pattern using regular expressions

    ```java
    "banana".replace("a", "");       // "bnn"
    "banana".replaceAll("[aeiou]", ""); // "bnn"
    ```

→ Both have the same result, but `replaceAll()` allows multiple types of characters to be specified at once.

#### Frequently used regular expression syntax

| expression | meaning |
| --- | --- |
| `[abc]` | one of a, b, c |
| `[^abc]` | Characters except a, b, c |
| `[a-z]` | english lowercase letters |
| `[A-Z]` | english capital letters |
| `[0-9]` | number |
| `.` | One random character (excluding line breaks) |
| `*` | The previous pattern is repeated 0 or more times |
| `+` | The previous pattern is repeated one or more times |
| `?` | The preceding pattern appears 0 or 1 time. |
| `^` | start of string |
| `$` | end of string |

<div class="notion-callout" markdown="1">

<div class="notion-callout-heading">
<span class="notion-callout-icon">💡</span>
</div>

Square brackets `[]` select one of the characters inside

</div>

### Sorting strings (1)

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/120850">https://school.programmers.co.kr/learn/courses/30/lessons/120850</a>

```java
import java.util.Arrays;

class Solution {
    public int[] solution(String my_string) {
        
        String answer2 = my_string.replaceAll("[^0-9]", "");
        
        int[] answer = new int[answer2.length()];
        
        for(int i=0; i<answer2.length(); i++) {
            answer[i] = answer2.charAt(i) - '0';
        }
        
        Arrays.sort(answer);
        
        return answer;
    }
}
```

#### Converting the character `1` to `(int)` does not result in the integer `1`.

```java
answer[i] = (int)answer2.charAt(i);
```

→ I couldn't remember this and tried to force type conversion again.

If you convert `char` to `int` like this, it is converted to the Unicode value of the corresponding character.

⇒ When characters are subtracted using the difference in code values ​​between characters, they are automatically calculated as `int` type, so there is no need for separate type conversion.

<div class="notion-callout" markdown="1">

<div class="notion-callout-heading">
<span class="notion-callout-icon">💡</span>
</div>

**Method 1.** **`'0'`** **Subtraction ← Simple, frequently used and recommended method**

Method 2. `Character.getNumericValue()`

<div class="notion-indent" markdown="1">

```java
answer[i] = Character.getNumericValue(answer2.charAt(i));
```

</div>

Method 3. `Integer.parseInt()`

<div class="notion-indent" markdown="1">

```java
answer[i] = Integer.parseInt(String.valueOf(answer2.charAt(i)));
```

→ `Integer.parseInt()` receives `String`, so `char` must be converted to `String` first.

</div>

</div>

### prime factorization

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/120852">https://school.programmers.co.kr/learn/courses/30/lessons/120852</a>

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public int[] solution(int n) {
        List<Integer> list = new ArrayList<>();
        
        int num = 2;
        
        while(n > 1) {
            if(n % num == 0) {
                if(list.isEmpty() || list.get(list.size()-1) != num) {
                    list.add(num);
                }
                n /= num;
            } else {
                num++;
            }
        }
        
        int[] answer = list.stream().mapToInt(Integer::intValue).toArray();
        
        return answer;
    }
}
```

#### Problem of not knowing the length of the array → Using ArrayList

```java
List<Integer> list = new ArrayList<>();

list.add(2);
list.add(3);
list.add(5);

// [2, 3, 5]
```

<div class="notion-callout" markdown="1">

<div class="notion-callout-heading">
<span class="notion-callout-icon">💡</span>
</div>

#### Comparison of array and ArrayList usage

| function | arrangement | ArrayList |
| --- | --- | --- |
| declaration | `int[] arr = new int[3]` | `List<Integer> list = new ArrayList<>()` |
| Add element | Size cannot be changed | `list.add(2)` |
| elemental access | `arr[i]` | `list.get(i)` |
| elemental crystals | `arr[i] = 2` | `list.set(i, 2)` |
| length | `arr.length` | `list.size()` |
| Contains elements or not | direct inspection | `list.contains(2)` |
| Check if empty | `arr.length == 0` | `list.isEmpty()` |

</div>

#### Converting ArrayList to int[]

```java
return list.stream().mapToInt(Integer::intValue).toArray();
```

<div class="notion-callout" markdown="1">

<div class="notion-callout-heading">
<span class="notion-callout-icon">💡</span>
</div>

Prime factorization → Must end when `n` becomes 1, not 0.

</div>

### Remove duplicate characters

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/120888">https://school.programmers.co.kr/learn/courses/30/lessons/120888</a>

```java
class Solution {
    public String solution(String my_string) {
        String answer = "";
        
        for(char c : my_string.toCharArray()) {
            if(answer.indexOf(c) == -1) {
                answer += c;
            } else {
                continue;
            }
        }
        
        return answer;
    }
}
```

#### Difference between `contains()` and `indexOf()`

| division | `contains()` | `indexOf()` |
| --- | --- | --- |
| role | Check for inclusion | See where it first appears |
| parameter | CharSequence (String, etc.) | char, String, etc. |
| return type | boolean | int |
| when it doesn't exist | false | -1 |
| when it exists | true | corresponding index |

→ At first, `contains()` was used, but an error occurred. The error occurred because the data types that could be received as parameters were different.

- `contains()` cannot receive `char` directly.

    - If you want to use it, you need to convert `char` to `String`

        ```java
        if (!answer.contains(String.valueOf(c))) {
            answer += c;
        }
        ```

#### `toCharArray()`

This is a method that converts the string `String` to the character array `char[]`.

→ `향상된 for문` using `:` cannot directly iterate over `String`, so it must be converted to a character array.

```java
// String[]로 변환
for (String c : my_string.split(""))

// char[]로 변환
for (char c : my_string.toCharArray())
```

- `향상된 for문` can be used on objects that implement arrays or Iterable (List, Set, etc.)

### Character that appears only once

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/120896">https://school.programmers.co.kr/learn/courses/30/lessons/120896</a>

```java
class Solution {
    public String solution(String s) {
        String answer = "";
        
        int[] arr = new int[26];
        
        for(int i = 0; i<s.length(); i++) {
            arr[s.charAt(i) - 'a'] += 1;
        }
        for(int i = 0; i<arr.length; i++) {
            if(arr[i] == 1) {
                answer += (char)(i+'a');
            }
        }
        
        return answer;
    }
}
```

#### Convert type `char` to type `int`

```java
for(int i = 0; i<s.length(); i++) {
    arr[s.charAt(i) - '0'] += 1;
}
for(int i = 0; i<arr.length; i++) {
    if(arr[i] == 1) {
        answer += (char)(i+'0');
    }
}
```

→ At first, as shown in the code above, `'0'` was added and subtracted to convert the `char` type alphabet to `int` type.

⇒ Because the index of `arr` must start from 0 to store the number of occurrences of the 26 alphabets, `'a'` must be added and subtracted, not `'0'`.

<div class="notion-indent" markdown="1">

for example

- `'a' - 'a'` → 0

- `'b' - 'a'` → 1

- `'c' - 'a'` → 2

</div>

#### When subtracting `'0'`

```java
// 숫자 문자 → 정수
int n = '5' - '0';       // 5

// 정수 → 숫자 문자
char c = (char)(5 + '0'); // '5'
```

→ Characters have Unicode values ​​internally, so they are calculated as follows:

#### When subtracting `'a'`

```java
// 알파벳 → 인덱스
int idx = 'c' - 'a';     // 2

// 인덱스 → 알파벳
char ch = (char)(2 + 'a'); // 'c'
```

### Finding divisors

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/120897">https://school.programmers.co.kr/learn/courses/30/lessons/120897</a>

```java
import java.util.List;
import java.util.ArrayList;

class Solution {
    public int[] solution(int n) {
        List<Integer> answer = new ArrayList<>();
        
        for(int i = 1; i<=n; i++) {
            if(n % i == 0) {
                answer.add(i);
            }
        }
        
        int[] answer2 = answer.stream()
                .mapToInt(Integer::intValue)
                .toArray();
        
        
        
        return answer2;
    }
}
```

You can also solve it like this:

```java
int[] answer2 = answer.stream()
                .mapToInt(x -> x)
                .toArray();
```

#### Comparison with existing code

```java
// 방법 1: 메서드 참조
.mapToInt(Integer::intValue)

// 방법 2: 람다 표현식 (명시적 언박싱)
.mapToInt(x -> x.intValue())

// 방법 3: 람다 표현식 (오토 언박싱)
.mapToInt(x -> x)
```

→ `x` on the left is the passed parameter, and `x` on the right is the value to be returned, which means returning the passed value.

- Auto Unboxing<br>
    Because `mapToInt()` requires `int` as a return value, `Integer` is automatically converted to `int`.

### Computing strings

<a class="notion-mention" href="https://school.programmers.co.kr/learn/courses/30/lessons/120902">https://school.programmers.co.kr/learn/courses/30/lessons/120902</a>

```java
class Solution {
    public int solution(String my_string) {
        int answer = 0;
        
        String[] a = my_string.split(" ");
        
        answer += Integer.parseInt(a[0]);
        
        for(int i = 1; i<a.length; i+=2) {
            if(a[i].equals("+")) {
                answer += Integer.parseInt(a[i+1]);
            } else {
                answer -= Integer.parseInt(a[i+1]);
            }
        }
        
        return answer;
    }
}
```

#### Error in previous code

```java
class Solution {
    public int solution(String my_string) {
        int answer = 0;
        
        char[] a = my_string.split(" ").toCharArray();
        
        answer += a[0] - '0';
        
        for(int i = 1; i<a.length; i*=2) {
            if(a[i] == '+') {
                answer += a[i+1] - '0';
            } else {
                answer -= a[i+1] - '0';
            }
        }
        
        return answer;
    }
}
```

1. Return type of `split()`<br>
    The return type of `split(" ")` is `String[]` → `toCharArray()` is a method used on a single string, so it cannot be used on an array.

    → The data type of the array must be changed to `String[]`, and the method of comparing operators must also be changed.

2. Convert numbers<br>
    `- '0'` is a method of converting one numeric character (`char`) to an integer → This time, multi-digit numeric strings can also be entered, such as `"12"` and `"25"`.

    <div class="notion-callout" markdown="1">

    <div class="notion-callout-heading">
    <span class="notion-callout-icon">💡</span>
    </div>

    `char` can store only one character, so multi-digit numbers such as `'12'` and `'36'` are not possible.

    </div>

    → Convert to number using `Integer.parseInt()`

3. Repeat statement increment formula

    ```java
    for(int i = 1; i < a.length; i *= 2)
    ```

    The desired index increase is `1 -> 3 -> 5 -> 7`, but when converted as follows, it becomes `1 -> 2 -> 4 -> 8`.

4. `String` Comparison formula<br>
    When comparing contents between `String`, `.equals()` should be used, not `==`.
