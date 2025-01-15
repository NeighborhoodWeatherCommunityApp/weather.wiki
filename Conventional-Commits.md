## Conventional Commits 정리

### Type의 종류
- feat: 새로운 기능 추가
- fix: 버그 수정
- docs: 문서만 변경
- style: 코드 의미에 영향을 미치지 않는 스타일 변경 (공백, 포매팅, 세미콜론 누락 등)
- refactor: 버그 수정이나 기능 추가가 아닌 코드 변경
- perf: 성능을 개선하는 코드 변경
- test: 누락된 테스트 추가 또는 기존 테스트 수정
- chore: 빌드 프로세스 또는 문서 생성 같은 부수적인 변경

### 설명

효과/효율적으로 release note 및 version 관리를 하기 위한 주요 규격 - Conventional Commits, Semantic Versioning, CHANGELOG.md에 관한 기록이다.

### 요약

Conventional Commits을 따라 commit log를 작성하면 release note 생성 및 versioning을 자동화할 수 있는 기반이 마련됨.

### [CHANGELOG.md](http://changelog.md/)

표준은 없으나, 큰 규모의 open source 프로젝트들이 따르는 일반적인 형식이 있음

**[CHANGLELOG.md](http://changlelog.md/) 파일 예제**

https://github.com/conventional-changelog/conventional-changelog/blob/master/packages/conventional-changelog-conventionalcommits/CHANGELOG.md

## Conventional Commits

### **목표**

- 스크립트로 [CHANGELOG.md](http://changelog.md/) 생성 허용
- git bisect 으로 커밋 무시 허용(포맷과 같은 중요한 커밋은 아님)
- 내역을 검색할 때 더 나은 정보 제공

### **Generating [CHANGELOG.md](http://changelog.md/)**

우리는 변경 로그에서 새로운 기능, 버그 수정, 변경 중단이라는 세 가지 섹션을 사용합니다. 이 목록은 릴리스를 수행할 때 스크립트로 생성될 수 있습니다. 관련 커밋에 대한 링크와 함께. 물론 실제 릴리스 전에 이 변경 로그를 편집할 수도 있지만 스켈레톤이 생성될 수도 있습니다.

마지막 릴리스 이후 모든 제목(커밋 메시지의 첫 줄) 목록:

`git log <last tag> HEAD --pretty=format:%s`

이 릴리스의 새로운 기능:

`git log <last release> HEAD --grep feature`

### **중요하지 않은 커밋 인식**

형식 변경(공백/빈 줄 추가/제거, 들여쓰기), 누락된 세미콜론, 코멘트 등이 있습니다. 따라서 변경 사항을 찾고 있을 때 이러한 커밋을 무시할 수 있으며, 이 커밋 내부에서는 논리 변경이 없습니다.

이등분할 때는 다음과 같은 방법으로 무시할 수 있습니다:

`git bisect skip $(git rev-list --grep irrelevant <good place> HEAD)`

### **내역 검색 시 자세한 정보 제공**

이렇게 하면 일종의 "맥락" 정보가 추가됩니다. 지난 몇 번의 각진 커밋에서 가져온 메시지를 살펴보세요:

- 문서 위젯의 작은 오타 수정(자습 지침)
- 시나리오 수정 테스트.애플리케이션 - 이전 iframe을 제거해야 합니다
- 문서 - 다양한 문서 수정
- 문서 - 추가 새 줄 제거
- Google에서 텍스트를 가져올 때 더블 라인 브레이크를 싱글로 대체합니다
- 설명서에서 속성에 대한 지원 추가

이 모든 메시지는 변경 사항의 위치를 지정하려고 합니다. 하지만 규칙을 공유하지 않습니다...

다음 메시지를 보세요:

- 댓글 삭제 수정
- 끊어진 링크 수정
- 약간의 리팩터링
- 링크가 있는지 확인하고 예외를 적용합니다
- 수정 사이트 맵에는 다음이 포함됩니다(대소문자 구분 Linux에서 작동)

커밋 내부에 무엇이 들어 있는지 짐작할 수 있나요? 이 메시지는 장소 지정을 놓칩니다... 그래서 코드의 일부와 비슷할 수 있습니다: 문서, 문서 분석기, 컴파일러, 시나리오-러너 등...

어떤 파일이 변경되었는지 확인하면 정보를 찾을 수 있지만 시간이 오래 걸립니다. 그리고 git 기록을 보면 우리 모두가 장소를 지정하려고 시도하지만 관습을 놓치는 것을 볼 수 있습니다.

---

### **커밋 메시지의 형식**

```
<타입>[적용 범위(선택 사항)]: <설명>

[본문(선택 사항)]

[꼬리말(선택 사항)]
```

> 커밋 메시지의 모든 줄은 100자를 넘을 수 없습니다! 이렇게 하면 메시지를 github에서 뿐만 아니라 다양한 git 도구에서도 더 쉽게 읽을 수 있습니다.
> 

### 제목줄

제목에는 변경 사항에 대한 간결한 설명이 포함되어 있습니다.

- **fix**
    - Semantic Version의 PATCH에 대응하는 Message Type이다.
    - 타입은 커밋에 애플리케이션의 버그 수정을 하는 내용을 포함하는 경우에 사용되어야 합니다.
- **feat**
    - Semantic Version의 MINOR에 대응하는 Message Type이다.
    - 커밋에 애플리케이션이나 라이브러리에 새로운 기능이 추가될 때 사용되어야 합니다.
- **BREAKING CHANGE(중요한 변경 사항)**
    - optional Body나 optional footer를 BREAKING CHANGE: 라는 text로 시작하면 이것은 기존 API와의 호환성을 지키지 않게 됨을 의미한다. Semantic Version의 MAJOR에 대응하고 어느 Message Type에도 적용할 수 있습니다.
- fix와 feat이 아닌 다른 type들을 추가해 사용할 수 있고 보편적으로 build, chore, ci, docs, feat, fix, perf, refactor, revert, style, test를 사용할 수 있다.

### 본문

Body (본문)는 **선택** 사항이며, 커밋에 대한 상세한 설명을 포함합니다. "무엇이" 변경되었는지와 "왜" 변경되었는지를 설명해야 합니다. 본문은 한 줄에 72자를 넘기지 않는 것이 좋습니다.

### 꼬리말

Footer (꼬리말)는 **선택** 사항이며, 커밋과 관련된 이슈 번호나 중요 정보를 포함할 수 있습니다. 특히 **BREAKING CHANGE(중요한 변경 사항)**와 같은 중요한 변경 사항을 기록할 때 사용됩니다.

### **Type의 종류**

- **feat**: 새로운 기능 추가
- **fix**:  버그 수정
- **docs**: 문서만 변경
- **style**: 코드 의미에 영향을 미치지 않는 스타일 변경 (공백, 포매팅, 세미콜론 누락 등)
- **refactor**: 버그 수정이나 기능 추가가 아닌 코드 변경
- **perf**: 성능을 개선하는 코드 변경
- **test**: 누락된 테스트 추가 또는 기존 테스트 수정
- **chore**: 빌드 프로세스 또는 문서 생성 같은 부수적인 변경

**허용된 `적용 범위`**

범위는 커밋 변경의 위치를 지정하는 것이면 무엇이든 될 수 있습니다. 예를 들어 $location, $browser, $compile, $rootScope, ngHref, ngClick, ngView 등…

**`설명`**

- **명령형, 현재형을 사용**하세요: “change”이지 “changed”도 아니고 “changes”도 아닙니다.
- 첫 글자를 대문자로 쓰지 마세요
- 끝에 점(.)이 없습니다

**메시지 본문**

- 명령형 사용 시 현재 시제와 마찬가지로 “change”이지 “changed”도 아니고 “changes”도 아닙니다.
- 변화에 대한 동기를 포함하고 이전 행동과 대조합니다.

**메시지 바닥글**

**Breaking changes(중요한 변경 사항)**

모든 주요 변경 사항은 변경 사항에 대한 설명, 정의 및 마이그레이션 참고 사항과 함께 바닥글에 언급되어야 함

```
BREAKING CHANGE: isolate scope bindings definition has changed and
    the inject option for the directive controller injection was removed.

    To migrate the code follow the example below:

    Before:

    scope: {
      myAttr: 'attribute',
      myBind: 'bind',
      myExpression: 'expression',
      myEval: 'evaluate',
      myAccessor: 'accessor'
    }

    After:

    scope: {
      myAttr: '@',
      myBind: '@',
      myExpression: '&',
      // myEval - usually not useful, but in cases where the expression is assignable, you can use '='
      myAccessor: '=' // in directive's template change myAccessor() to myAccessor
    }

    The removed `inject` wasn't generaly useful for directives so there should be no code using it.

```

**Referencing issues**

닫힌 버그는 다음과 같이 "닫힘" 키워드로 접두사를 붙여 바닥글의 별도 줄에 나열해야 합니다.

```
Closes #234

```

여러 버그를 닫는 경우

```
Closes #123, #245, #992

```

예시

```
feat($browser): onUrlChange event (popstate/hashchange/polling)

Added new event to $browser:
- forward popstate event if available
- forward hashchange event if popstate not available
- do polling when neither popstate nor hashchange available

Breaks $browser.onHashChange, which was removed (use onUrlChange instead)

```

```
fix($compile): couple of unit tests for IE9

Older IEs serialize html uppercased, but IE9 does not...
Would be better to expect case insensitive, unfortunately jasmine does
not allow to user regexps for throw expectations.

Closes #392
Breaks foo.bar api, foo.baz should be used instead

```

```
feat(directive): ng:disabled, ng:checked, ng:multiple, ng:readonly, ng:selected

New directives for proper binding these attributes in older browsers (IE).
Added coresponding description, live examples and e2e tests.

Closes #351

```

```
style($location): add couple of missing semi colons

```

```
docs(guide): updated fixed docs from Google Docs

Couple of typos fixed:
- indentation
- batchLogbatchLog -> batchLog
- start periodic checking
- missing brace

```

```
feat($compile): simplify isolate scope bindings

Changed the isolate scope binding options to:
  - @attr - attribute binding (including interpolation)
  - =model - by-directional model binding
  - &expr - expression execution binding

This change simplifies the terminology as well as
number of choices available to the developer. It
also supports local name aliasing from the parent.

BREAKING CHANGE: isolate scope bindings definition has changed and
the inject option for the directive controller injection was removed.

To migrate the code follow the example below:

Before:

scope: {
  myAttr: 'attribute',
  myBind: 'bind',
  myExpression: 'expression',
  myEval: 'evaluate',
  myAccessor: 'accessor'
}

After:

scope: {
  myAttr: '@',
  myBind: '@',
  myExpression: '&',
  // myEval - usually not useful, but in cases where the expression is assignable, you can use '='
  myAccessor: '=' // in directive's template change myAccessor() to myAccessor
}

The removed `inject` wasn't generaly useful for directives so there should be no code using it.
```