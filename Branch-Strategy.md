- Ref: [https://www.flagship.io/git-branching-strategies/](https://www.flagship.io/git-branching-strategies/)
- Github Flow로 하기로 결정
    - 이유: git-flow에 비해 관리하는 브랜치 갯수가 적기 때문에 버전 관리가 쉽고, PR을 통해 팀원과 상의 후 merge해서 main 브랜치에서 배포해도 충분하다고 생각함

```
# main [Infinite Lifetime]
- 사용자에게 배포된 코드를 관리하는 브랜치
- Tag를 붙여서 release 이력을 관리한다. 

# feature, refactor, fix [Short Lifetime]
- main 브랜치에서 분기된다.
- 출시를 하기 위해 main에 PR을 보내면 머지될 수 있다. 
- Example
	- feature/#15-login
	- refactor/#30-community-page
	- fix/#54-navbar-bug
```