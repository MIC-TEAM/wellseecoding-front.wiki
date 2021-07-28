# 💻 웰시코딩 프론트엔드 협업 규칙
>  7월 27일 | 프론트엔드 회의록 정리

<br>


## 🛠 기술스택

- React(Next.js)
- Typescript
- redux
- redux-saga
- axios
- emotion.js
- yarn

<br>

## 🏷 브런치 전략

### Git-flow
- master : 제품 출시 버전
- develop : 다음 버전 개발
- feature/{Task번호} : 기능 개발
- release : 제품 출시 준비 (qa 진행)
- hotfix : 라이브(master) 긴급 버그 수정

<br>

## 📃 Commit 메시지 규칙

- add : 코드나 테스트, 예제, 문서 등의 추가에 대한 커밋
- feat : 새로운 기능에 대한 커밋
- docs : 문서 수정에 대한 커밋
- fix : 수정에 대한 커밋
- refactor : 코드 리팩토링에 대한 커밋
- test : 테스트 코드 대한 커밋
- Remove : 삭제에 대한 커밋
- update : (ex) Update A to B | a를 b로 업데이트에 대한 커밋


<br>

## 📝 디렉토리 & 파일 관리

![](https://images.velog.io/images/leemember/post/6234b85a-63d6-4833-b8c7-7cc4535b5889/KakaoTalk_Photo_2021-07-28-01-26-20.png)

- 이런 식으로 한 컴포넌트를 생성할 때 폴더명을 컴포넌트 이름으로 하고 index와 style로 구분합니다.
- 단, pages 폴더내 컴포넌트는 jsx와 style을 분리하지 않고 하나의 페이지 컴포넌트에 구현 (url 생성 이슈)

<br>

### Object Styles Convention

- 카멜 기법

(ex) hotpink, hotpinkHoverOrFocus, hotpinkWithBlackBackground

<br>

## 👩🏻‍🎤 emotion 작업

<br>

![](https://images.velog.io/images/leemember/post/959f2210-7b18-4685-8993-175e83d9c05a/%E3%85%87%E3%85%87.png)

이런식으로 작업하기. 이렇게 작업하면 좋은점 알아봤습니다.

- tsx 안에서 이게 어떤 태그인지 바로 알 수 있다는 점 (styled-components 같은 경우에는 컴포넌트 이름에 div나 p를 써놓지 않으면 이게 어떤 태그인지 알 수 없습니다.)

### emotion | 자주 사용하는 레이아웃, 포인트컬러, 반응형

자주 사용하는 레이아웃과 포인트컬러 그리고 반응형 사이즈는 글로벌하게 사용할 수 있도록 공동 폴더에 작업하시면 될 것 같습니다. 
- 공통 스타일 : src/utils/global-styles.ts
- 레이아웃 : src/components/common/Layout.tsx
- 포인트 컬러 : src/utils/color.ts
- 반응형 사이즈 : src/utils/media-query.ts

> 참고자료 : https://www.howdy-mj.me/css/emotion.js-intro/