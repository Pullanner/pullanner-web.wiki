<h2>Commit Convention</h2>
<h3>💬 Commit Type and Description</h3>


Type | Description
-- | --
Feat | 새로운 기능 추가
Design | CSS 등 UI 디자인 변경
Refactor | 코드 리팩토링
Fix | 버그 수정
Docs | 문서 작업, 수정
Style | 코드 스타일 및 포맷 변경(코드 자체의 변경은 없는 경우, 함수/ 변수명 변경 포함)
Test | 테스트 코드 작성, 테스트 리팩토링(프로덕션 코드 변경 X)
Chore | 소스 코드를 건들지 않는 작업 - 빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우(ex: gitignore)
Init | 초기화
Build | 빌드 관련 파일 수정
CI | CI 관련 설정 수정
Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만 수행
Remove | 파일을 삭제하는 작업만 수행


<h3>💬 Commit message &amp; Description</h3>
<pre><code class="language-tsx">[#Issue Number] Type: commit title

Description 
</code></pre>
<h3>💬 Commit Rules</h3>
<blockquote>
<p>Reference: <a href="https://jaeheon.kr/257">커밋을 잘게 쪼개자 - 커밋은 언제 하는 것이 가장 좋을까?</a></p>
</blockquote>
<p>1. <strong>커밋을 하는 단위는</strong> <strong>커밋 메시지 한 줄로 설명할 수 있는 행동</strong>이어야 한다.</p>
<p>2. <strong>커밋을 잘게 쪼개자 ―</strong> 커다란 커밋보단 너무 상세하더라도 작은 커밋이 더 낫다.</p>
<p>3. <strong>복잡한 커밋보단 간단한 커밋</strong> <strong>―</strong> 한 커밋의 한 파일에서 2가지 액션이 들어가는 순간, 해당 커밋은 복잡한 커밋이 된다. (커밋의 type을 섞지 말자)</p>
## Commit Convention

### 💬 Commit Type and Description

| Type | Description |
| --- | --- |
| Feat | 새로운 기능 추가 |
| Design | CSS 등 UI 디자인 변경 |
| Refactor | 코드 리팩토링 |
| Fix | 버그 수정 |
| Docs | 문서 작업, 수정 |
| Style | 코드 스타일 및 포맷 변경(코드 자체의 변경은 없는 경우, 함수/ 변수명 변경 포함) |
| Test | 테스트 코드 작성, 테스트 리팩토링(프로덕션 코드 변경 X) |
| Chore | 소스 코드를 건들지 않는 작업 - 빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우(ex: gitignore) |
| Init | 초기화 |
| Build | 빌드 관련 파일 수정 |
| CI | CI 관련 설정 수정 |
| Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만 수행 |
| Remove | 파일을 삭제하는 작업만 수행 |

### 💬 Commit message & Description

```tsx
[#Issue Number] Type: commit title

Description 
```

### 💬 Commit Rules

> Reference: [[커밋을 잘게 쪼개자 - 커밋은 언제 하는 것이 가장 좋을까?](https://jaeheon.kr/257)](https://jaeheon.kr/257)
> 

1. **커밋을 하는 단위는** **커밋 메시지 한 줄로 설명할 수 있는 행동**이어야 한다.

2. **커밋을 잘게 쪼개자 ―** 커다란 커밋보단 너무 상세하더라도 작은 커밋이 더 낫다.

3. **복잡한 커밋보단 간단한 커밋** **―** 한 커밋의 한 파일에서 2가지 액션이 들어가는 순간, 해당 커밋은 복잡한 커밋이 된다. (커밋의 type을 섞지 말자)