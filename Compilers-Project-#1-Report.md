# Compilers Project #1 Report

***2023.10.16***
<br>
**컴퓨터소프트웨어학부 2021038122 나지연**

---

**Execution environment :** 

Macbook Pro, M1, 2020 - macOS Ventura 13.3.1 (a)

Apple clang version 14.0.3 (clang-1403.0.22.14.1)

flex 2.6.4 Apple(flex-34)

**Compilation Method :**

```bash
$ make all
$ ./cminus_cimpl <filename>
$ ./cmiuns_lex <filename>
```

<br>

### Implementation : globals.h

---

- reserved word 개수를 C-Minus에 맞게 수정
- Tiny token을 지우고, C-Minus reserved word에 맞게 token 타입 수정
- special symbol을 C-minus에 맞게 수정

---

### Implementation : util.c

---

- `printToken()` 함수를 바뀐 token들에 대하여 어떻게 출력할지 수정

---

### Implementation : scan.c

---

- C-Minus의 reserved word에 맞게 lookup table 수정
- `StateType` 에서 ***INASSIGN*** state를 삭제하고, ***INEQ, INLT, INGT, INNE, INOVER, INCOMMENT_*** state를 추가

- 변경된 token에 맞게 `getToken()`의 switch문 수정
    - **‘ / ’**가 들어오면 ***INOVER*** state로 보내준다.
    - 변경된 token들에 대한 case들을 추가한다.
    - ***INEQ, INLT, INGT, INNE*** case에 대한 코드를 추가한다.
    - ***INOVER*** state에서 **‘ * ‘** 가 들어오면 ***ICOMMENT*** state로 보내주고, 다른 token이 들어온다면 현재 token을 ***OVER***로 반환한다.
    - ***INCOMMENT*** state에서 계속하여 token을 받다가 **‘ * ‘** 가 들어오면 ***ICOMMENT_*** state로 보내준다.
    - ***ICOMMENT_*** state에서 **‘ / ‘** 가 들어오면 ***START*** state로 보내준다.
    - 만약 주석이 ‘ /* ‘ 가 들어오고, ‘ */ ‘ 가 입력되지 않은 상태로 끝나면 EOF로 끝내도록 ***ICOMMENT***와 ***ICOMMENT_*** state에서 EOF가 들어오는지 확인하는 코드를 추가한다.
    - Tiny compiler와 달리 C-Minus는 Tiny와 ID에 대한 regular expression이 다르므로, ***INID*** state에서 이후에 digit이 들어오는지 확인하는 코드를 추가한다.
    

---

### Implementation : cminus.l

---

- ***ID***의 regular expression을 C-Minus에 맞게 수정
    
    ```c
    identifier  {letter}({letter}|{digit})*
    ```
    
- **Rule Section**에서 변경된 token들에 대한 rule을 변경
    - **“ /* ”**가 들어오면 **‘ *** ’와 **‘ / ’**가 연속으로 들어올때까지 while문을 돌게한다.
    - 주석이 닫히지 않고 끝나면 EOF로 끝나도록해주는 코드를 추가한다.
        
        ```c
        if (c == EOF || c == '\0') return ENDFILE;
        ```
        

---

### Result

---

![C : test.cm](Compilers%20Project%20#1%20Report%2030288f2cda354dd8ace4c8b5086f1cd5/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2023-10-13_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_3.55.47.png)

C : test.cm

![C : tes2.cm, test3.cm, test4.cm](Compilers%20Project%20#1%20Report%2030288f2cda354dd8ace4c8b5086f1cd5/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2023-10-13_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_3.56.23.png)

C : tes2.cm, test3.cm, test4.cm

![C : test5.cm](Compilers%20Project%20#1%20Report%2030288f2cda354dd8ace4c8b5086f1cd5/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2023-10-13_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_3.56.41.png)

C : test5.cm

![Lex : test.cm](Compilers%20Project%20#1%20Report%2030288f2cda354dd8ace4c8b5086f1cd5/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2023-10-13_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_4.02.13.png)

Lex : test.cm

![Lex : tes2.cm, test3.cm, test4.cm](Compilers%20Project%20#1%20Report%2030288f2cda354dd8ace4c8b5086f1cd5/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2023-10-13_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_4.02.26.png)

Lex : tes2.cm, test3.cm, test4.cm

![Lex : test5.cm](Compilers%20Project%20#1%20Report%2030288f2cda354dd8ace4c8b5086f1cd5/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2023-10-13_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_4.02.39.png)

Lex : test5.cm
