### 📄 페이지구조
* Login 로그인
* IssueList 이슈 목록
* AddIssue 이슈 작성
* IssueDetail 이슈 상세
* LabelList 레이블 목록
* MilestoneList 마일스톤리스트

### 🤓 이번프로젝트 마인드셋
- 매일 부족한점과 칭찬 하나씩 해보기
- 최적화 관련한거 하나 해보기
- 에러처리 열심히!!
- Recoil 과 타입스크립트 타파!
- 습관적인 코드 복붙 하지 않기 (학습단계에서는 직접 타이핑 해보고 느끼는 것이 중요하다)
- 개선점을 발견하는 즉시 적용하자 ( 코드를 구현하다가 이런 부분은 따로 분리해야할 것 같은데~ 이런경우가 생기는데 그럴때마다 미루지 말고 바로바로 행해서 깔끔한 코드를 만들자!!!!)

### 🐾 프로젝트를 통해 배운 좋은 코드를 향한 한걸음
사용자는 권리만 제공할 뿐, 정보는 내가 지켜야 한다.
: 단순히 구현이 된다고 지나치지 않고 사용자의 정보가 안전하고 노출되지 않는지도 고려할 줄 알아야 한다. 큰 서비스에 가게 되었을 때 엄청난 이슈가 될 가능성이 있으니 미리 조심해야 한다.


<details>
<summary>📕공부한 자료</summary>
<div markdown="1">
- Swtich 공부

  - Swtich  쓰는것과 안쓰는 것의 차이를 알고 있는가?

   [https://baeharam.netlify.app/posts/react/why-switch-is-needed](https://baeharam.netlify.app/posts/react/why-switch-is-needed)

- 이벤트 위임

  - [ ] 이벤트 위임의 정의
  - [ ] Component에 직접 걸지 않고 HTML element 에 걸어야 하는이유가 무엇인지?

- API 요청시 `namespace`  사용?

- selector 동작 방식

  - 간단설명

    `selector` : Recoil atom 의 상태를 구독하며 그 상태가 변경되면 재렌더링됨

    component를 callback에 넣어두고 렌더링 시키는 방식

    장점: data를 캐싱하는 점 - 요청을 한번 보내고 라벨의 데이터들이 다 나와야 함 

    useFetch , axios 를 사용하면 버튼을 누를때마다 데이터를 저장해놓고  다른데서 사용시 요청해야 함

    하지만, selector는 data를 저장해두면 `useRecoilValue` 를 가지고 data마음대로 불러와서 사용

  - API 요청시 사용한 방법

    1. atom 은 true, false값을 가지고 있다. 

    2. selector은 그 불린값을 구독하고 있다가 변경되면 렌더링

    3. selecotr은 처음 렌더링시 fetch 해옴 → db 수정이 되면 → atom 값 변경 → selector 재렌더링

       → 버튼 클릭해서 나오는건 이미 셀렉터 완료된 자료

    결론!  atom을 구독하고 있으며 data 변경이 잇을 대 atom을 변경함으로써 데이터 재요청

  - 🔗 selector 비동기처리 참고링크

    [https://kkangil.github.io/2020/05/24/React-recoiljs-알아보기/](https://kkangil.github.io/2020/05/24/React-recoiljs-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B8%B0/)
    [https://taegon.kim/archives/10105](https://taegon.kim/archives/10105)

    [https://codesandbox.io/s/white-snowflake-gg6gx?file=/src/User.js](https://codesandbox.io/s/white-snowflake-gg6gx?file=/src/User.js)

- React.lazy

  [https://ko.reactjs.org/docs/code-splitting.html#error-boundaries](https://ko.reactjs.org/docs/code-splitting.html#error-boundaries)
  [https://recoiljs.org/ko/docs/guides/asynchronous-data-queries/#error-handling-에러-처리하기](https://recoiljs.org/ko/docs/guides/asynchronous-data-queries/#error-handling-%EC%97%90%EB%9F%AC-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0)

- 에러처리 , catch

  - [ ] Authenticaiton catch 처리
  - [ ] errorboundary 의 개념

  [https://ko.reactjs.org/docs/code-splitting.html#error-boundaries](https://ko.reactjs.org/docs/code-splitting.html#error-boundaries)

- base URL 처리

  [https://www.notion.so/Styled-Component-ThemeProvider-9845e176a7c440f7b32cc71555c3a589](https://www.notion.so/Styled-Component-ThemeProvider-9845e176a7c440f7b32cc71555c3a589)

- key 값은props로 쓰지 않음

  (참고) key 값 넣어야 하는 이유 :[https://react.vlpt.us/basic/11-render-array.html](https://react.vlpt.us/basic/11-render-array.html)

- StrictMode  끔

  - React Strict 모드와 일반 모드의 차이

- Recoil

  [https://tv.naver.com/v/16970954](https://tv.naver.com/v/16970954)

  [https://velog.io/@silver23rain/Recoil](https://velog.io/@silver23rain/Recoil)

  [https://taegon.kim/archives/10105](https://taegon.kim/archives/10105)
  [https://taegon.kim/archives/10125](https://taegon.kim/archives/10125)

  [https://velog.io/@juno7803/Recoil-Recoil-200-활용하기](https://velog.io/@juno7803/Recoil-Recoil-200-%ED%99%9C%EC%9A%A9%ED%95%98%EA%B8%B0)

</div>
</details>

