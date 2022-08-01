# ✅ Commit Messge Convention - Git
> 커밋 메시지를 작성할 때는 원칙을 정하고 일관성 있게 작성해야 한다. 
- 참조 : [유다시티(Udacity)](https://udacity.github.io/git-styleguide/)

## 1. Commit Message Structure
> 커밋 메시지는 Title, Body, Footer 형식으로 빈 줄을 추가하여 구분을 한다. Footer의 경우 선택

```
type: Subject

body

footer
```

## 2. Commit Type
1. feat : 새로운 기능 추가
2. fix : 버그 수정
3. docs : 문서 수정
4. style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
5. refactor : 코드 리펙토링
6. test : 테스트 코드, 리펙토링 테스트 코드 추가
7. chore : 빌드 업무 수정, 패키지 매니저 수정

## 3. Subject
- 제목은 최대 50자의 제한이 있다.
- 과거형을 사용하지 않고 명령형을 사용한다.
  - ex) changed, changes (x) -> change (0)

## 4. Body
- 반드시 작성할 필요는 없다. (선택)
- 추가적인 설명이 필요할 때 작성한다.
- Body를 작성할 때 Title과 Body 사이에 한 줄의 공간이 반드시 있어야 한다.
- 최대 72자의 제한이 있다.

## 5. Footer
- Footer는 선택사항
- issue tracker id를 작성할 때 사용한다.
## Example
```
feat: Summarize changes in around 50 characters or less

More detailed explanatory text, if necessary. Wrap it to about 72
characters or so. In some contexts, the first line is treated as the
subject of the commit and the rest of the text as the body. The
blank line separating the summary from the body is critical (unless
you omit the body entirely); various tools like `log`, `shortlog`
and `rebase` can get confused if you run the two together.

Explain the problem that this commit is solving. Focus on why you
are making this change as opposed to how (the code explains that).
Are there side effects or other unintuitive consequences of this
change? Here's the place to explain them.

Further paragraphs come after blank lines.

 - Bullet points are okay, too

 - Typically a hyphen or asterisk is used for the bullet, preceded
   by a single space, with blank lines in between, but conventions
   vary here

If you use an issue tracker, put references to them at the bottom,
like this:

Resolves: #123
See also: #456, #789
```