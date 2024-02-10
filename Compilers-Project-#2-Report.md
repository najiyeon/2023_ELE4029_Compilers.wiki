# Compilers Project #2 Report

***2023.10.16***
**컴퓨터소프트웨어학부 2021038122 나지연**

<br>

**Execution environment :** 

Macbook Pro, M1, 2020 - macOS Ventura 13.3.1 (a)

Apple clang version 14.0.3 (clang-1403.0.22.14.1)

flex 2.6.4 Apple(flex-34)

**Compilation Method :**

```bash
$ make
$ ./cminus_parser <filename>
```

<br>

### Implementation : cminus.y



**fun_declaration**

- `newTreeNode`를 만들어서 `lineno`, `type`, `name` 저장
- `child`로 `params`와 `compound_stmt` 저장
- 메모리 해제

**params**

- `params`가 `VOID`인 경우, `newTreeNode(Params)`를 만들어서 `flag`를 `TRUE`로 바꾸어준다.

**param_list**

- `param_list COMMA param`일 경우, `param_list`의 `sibling`으로 `param`을 추가해준다.

**param**

- `type_specifier identifier`의 경우, `lineno`, `type`, `name`을 저장하고 메모리를 해제해준다.
- `type_specifier identifier LBRACE RBRACE`의 경우, 마찬가지로 `lineno`, `type`, `name`을 저장하는데, `type`이 array가 된다.

**compound_stmt**

- `child`로 `local_declarations`과 `statement_list`를 저장해준다.

**local_declarations**

- `local_declarations var_declaration`의 경우, `local_declarations`의 `sibling`으로 `var_declaration`을 추가해준다.

**statement_list**

- `statement_list statement`의 경우, `statement_list`의 `sibling`으로 `statement`를 추가해준다.

**selection_stmt**

1. `IF LPAREN expression RPAREN statement ELSE statement`
- 첫번째 `statement`가 `IfStmt`이면서 `t->flag != TRUE`(if else 가 아님)인 경우
    - `newTreeNode(IfStmt)`를 만들고,
    - `child`로 `expression`과 첫번째 `statement`를 넣어주고,
    - 첫번째 `statement`의 `flag`를 `TRUE`로 변경해주고(if else statement),
    - 첫번째 `statement`의 `child`로 `ELSE`뒤의 `statement`를 넣어준다.
- 첫번째 `statement`가 `IfStmt`가 아니거나 `IfStmt`이지만 if else인 경우
    - `newTreeNode(IfStmt)`를 만들고,
    - `child`로 `expression`과 두개의 `statement`를 넣어주고,
    - `TRUE`로 변경해준다. (if else statement)

1. `IF LPAREN expression RPAREN statement`
- `newTreeNode(IfStmt)`를 만들어서 `child`로 `expression`과 `statement`를 넣어준다.

**expression_stmt**

- `expression SEMI`일 경우 `$$=$1`로, `SEMI`일 경우 `$$=NULL`로 설정해준다.

**iteration_stmt**

- `newTreeNode(WhileStmt)`를 만들어서 `child`로 `expression`과 `statement`를 넣어준다.

**return_stmt**

- `RETURN SEMI`일 경우, `flag`를 `TRUE`로 설정해준다. (non-value return statement)
- `RETURN expression SEMI`일 경우, `child`로 `expression`을 넣어준다.

**expression**

- `var ASSIGN expression`의 경우, `newTreeNode(AssignExpr)`를 만들어, `child`로 `var`과 `expression`을 넣어준다.

**var**

- `identifier`일 경우, `name`을 저장
- `identifier LBRACE expression RBRACE`일 경우, `name`을 저장하고 `expression`(Array size)을 `child`로 저장해준다.

**simple_expression**

- `additive_expression relop additive_expression`의 경우, newTreeNode(BinOpExpr)를 만들어서 opcode를 저장해주고, child로 `additive_expression` 두 개를 넣어준다.

**relop**

- `LE`, `LT`, `GT`, `GE`, `EQ`, `NE` 각각의 `opcode`를 저장해준다.

**additive_expression**

- `additive_expression addop term`의 경우, `opcode`를 저장, `child`에 `additive_expression`과 `term`을 넣어준다.

**addop**

- `PLUS`, `MINUS` 각각의 `opcode`를 저장해준다.

**term**

- `term mulop factor`의 경우, `opcode`를 저장, `child`로 `mulop`와 `factor`를 저장해준다.

**mulop**

- `TIMES`, `OVER` 각각의 `opcode`를 저장해준다.

**factor**

- `LPAREN expression RPAREN`일 경우 `$$ = $2`로,
- `var`, `call`, `number`일 경우 `$$ = $1`로 설정해준다.

**call**

- `newTreeNode(CallExpr)`를 만들고, `name`과 `child`에 `args`를 저장한다.

**args**

- `arg_list`, `empty` 두 경우 모두 `$$=$1`으로 설정해준다.

<br>

### Result

**test1 result**


<img src="https://github.com/najiyeon/2023_ELE4029_Compilers/assets/113894257/27c31259-c2af-40bf-afb5-ea65732902fb" width="500"></img>



**test2 result**


<img src="https://github.com/najiyeon/2023_ELE4029_Compilers/assets/113894257/757c72a1-20a4-4737-ba9b-3bf3d6a395dc" width="500"></img>
