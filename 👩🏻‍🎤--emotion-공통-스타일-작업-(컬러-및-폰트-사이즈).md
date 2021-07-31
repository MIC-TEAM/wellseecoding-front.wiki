# Emotion 공통 스타일 작업 공지


## 자주 사용 될 스타일 파일
- styles/common 이 경로에 관리

![](https://images.velog.io/images/leemember/post/12408f6a-0876-43a4-bf53-414925b19cd0/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-08-01%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%201.40.59.png)

<br />

## 포인트 컬러 & 폰트 사이즈

1. 포인트컬러


![](https://images.velog.io/images/leemember/post/1e575044-3bbb-4916-95a7-54da6da238f7/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-08-01%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%201.10.13.png)

진아님이 작업해주신 피그마에 주요 컬러차트 보고 컬러 헥스코드를 만들었습니다.

<br>

2. 폰트사이즈

![](https://images.velog.io/images/leemember/post/4d5c62ab-6cd8-4426-ac9e-559aa101ff48/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-08-01%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%202.02.04.png)

이것도 피그마 참고하여 타이틀 폰트사이즈는 24px을 사용하기 때문에 px값을 rem으로 변환하여 정리했습니다. <br>
title 객체명 외에 fs20, fs18, fs16, fs14 는 font-size에 px 단위를 말하는 것이며 px -> rem으로 변환된 것입니다. <br>
rem 값을 사용하는 이유는 반응형 작업물을 만들때 절대값인 px로 작업을 하면 브레이크 포인트마다 일일이 찾아서 px값을 수정해야 하는 엄청난 수고를 하게되는데 이런 노동을 덜기 위해 상대 값인 rem 수치를 사용합니다. 


![](https://images.velog.io/images/leemember/post/35d3703c-074a-4be5-800a-191ef048282e/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-08-01%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%202.17.36.png)

여기서 `export const Common = {` Common 이 변수명이고, `colors` 와 `fontSize`가 객체명이며 그 안에 있는 컬러명과 폰트사이즈명이 속성값입니다.

<br />

## 적용 방법

![](https://images.velog.io/images/leemember/post/4e21869e-6060-4d3a-9f61-9fe2d7a4bac0/KakaoTalk_Photo_2021-08-01-01-49-12.jpeg)

사용하고자 하는 속성들은 `background: ${Common.colors.orange};` = `${변수명.객체명.속성명}` 이런식으로 사용해주시면 됩니다.


![](https://images.velog.io/images/leemember/post/d3d4ed5f-a386-4e81-94b4-5fc3f75838d2/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-08-01%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%202.31.18.png)


#### 추후에 공통 컴포넌트 레이아웃도 작업한 뒤, 수월한 작업이 진행될 수 있도록 공지 하겠습니다. 감사합니다 :)



