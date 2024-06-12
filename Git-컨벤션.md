## Git
### Commit 규칙
```
[type]: [subject]

[body]
```
#### type 종류
| Type     | 종류                                      |
|----------|------------------------------------------|
| feat     | 새로운 기능 추가, CSS 변경                    |
| fix      | 버그 수정                                  |
| style    | 코드 포맷팅, 세미콜론 추가 등 코드 변경이 없는 경우 |
| docs     | 문서 수정                                 |
| refactor | 코드 리팩토링                              |
| conf     | 패키지 매니저 등 빌드 관련 설정 수정            |
| test     | 테스트 코드 작성                           |
| chore    | 그 외 자잘한 수정 및 설정                   |
---
### Branch 규칙
- Issue 하나당 하나의 branch를 생성하여 관리

ex) `feature/{issue-number}-add-some-component`
#### prefix
| Prefix   | 설명             |
|----------|-----------------|
| feature/ | 새로운 기능 추가    |
| fix/     | 버그 수정         |
| ...      | ...             |
