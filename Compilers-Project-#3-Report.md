# Compilers Project #3 Report

***2023.12.19***
**컴퓨터소프트웨어학부 2021038122 나지연**


**Execution environment :** 

Macbook Pro, M1, 2020 - macOS Ventura 13.6.1

Apple clang version 14.0.3 (clang-1403.0.22.14.1)

flex 2.6.4 Apple(flex-34)

**Compilation Method :**

```bash
$ chmod +x testcase_result.sh
$ ./testcase_result.sh
```

<br>

### Implementation : insertNode()



**Params**

- `t->type`이 `Void`, `VoidArray`인 경우, `VoidTypeVariableError`를 발생시킨다.
- `lookupSymbolInCurrentScope`로 현재 scope에서 `t→name`을 가진 symbol을 찾아 존재한다면 `RedefinitionError`를 발생시킨다.
- 새로운 variable symbol을 현재 scope의 symbol table에 insert한다.

**VarAccessExpr**

- `lookupSymbolInCurrentScope`로 현재 scope에서 `t→name`을 가진 symbol을 찾아 존재하지 않는다면 `UndeclaredVariableError`를 발생시킨다.
- 존재하는 경우에는 이미 선언되어있는 것이므로 `appendSymbol`로 symbol table의 entry를 update한다.

<br>

### Implementation : checkNode()


**IfStmt & WhileStmt**

- `t->child[0]->type`이 `Integer`가 아닌 경우, `InvalidConditionError`를 발생시킨다.

**ReturnStmt**

- 반환값이 있는 경우(`t->child[0] != NULL`), `currentScope->func`의 반환 type과 실제 반환 type이 다르면 `InvalidReturnError`를 발생시킨다.
- 반환값이 없는 경우(`t->child[0] == NULL`), `currentScope->func`의 반환 type이 Void가 아니라면 `InvalidReturnError`를 발생시킨다.

**AssignExpr & BinOpExpr**

- 두 개의 피연산자의 type이 서로 다른 경우(`t->child[0]->type != t->child[1]->type`)
    - 현재 노드의 `kind`가 `AssignExpr`라면 `InvalidAssignmentError`를 발생시킨다.
    - 그 외의 경우는 `InvalidOperationError`를 발생시킨다.

**CallExpr**

- argument가 없는데 실제 parameter가 `Void`가 아닌 경우, `InvalidFunctionCallError`를 발생시킨다.
- argument가 있는 경우
    - 각 argument와 parameter간의 type이 일치하는지 확인하고, 일치하지 않는 경우 `InvalidFunctionCallError`를 발생시킨다.
    - 루프를 빠져나왔을 때 argument나 parameter 중에 남아있는 것이 있다면 argument와 parameter의 개수가 일치하지 않는 것으로, 이 역시 `InvalidFunctionCallError`를 발생시킨다.

**VarAccessExpr**

- 배열이 아닌 variable에 대해 indexing을 하려는 경우, `ArrayIndexingError2`를 발생시킨다.
- 배열 indexing에 사용된 index의 type이 `Integer`이 아닌 경우, `ArrayIndexingError`를 발생시킨다.

<br>

### Result


- my_result와 testresult의 비교를 위해 shellscript의 output file 이름 설정을 바꿨다.


<img src="https://github.com/najiyeon/2023_ELE4029_Compilers/assets/113894257/8f5c5a79-34f6-417e-94e6-9c468c4e9b45" width="600"></img>



- 실행을 시키면 아래와 같은 문구가 뜨며 output file이 저장된다.


<img src="https://github.com/najiyeon/2023_ELE4029_Compilers/assets/113894257/070647af-313b-40f4-8647-8f689e92e971" width="600"></img>


- 테스트 결과 비교


<img src="https://github.com/najiyeon/2023_ELE4029_Compilers/assets/113894257/af68ccd9-6350-45ff-8a10-9811d9059b33" width="600"></img>
