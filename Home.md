🌘 **SPACECODE Wiki**
=================

## 01. 소개
<br>

> 쉽게 이용가능한 프론트엔드 코드 모음집, **SPACECODE**

<br>

SPACECODE는 코딩 초보자도 쉽게 프론트엔드 디자인을 구현할 수 있도록 CSS, API, JavaScript 코드를 제공하는 사이트이다.

사용자는 각 화면에 보이는 버튼을 클릭해 원하는 코드를 쉽게 확인하고 사용할 수 있다. SPACECODE는 기존에 흩어져 있던 코드들을 찾고 사용하는 데 많은 시간이 걸렸던 불편함을 해소한다.  

<br>

## 02. 사용법
<br>

| **항목**       | **설명** |
|----------------|----------|
| `Home`      | SPACECODE에 대한 간단한 사용법과 함께 기여자를 소개하고 있다. |
| `CSS`        | 다양한 CSS 애니메이션을 모아놓은 페이지로, 화면에 나타나는 애니메이션을 보고 마음에 드는 애니메이션의 그림의 돋보기를 클릭하면, 해당 애니메이션을 구현할 수 있는 코드 창이 뜬다. |
| `API`        | 다양한 API 기능을 모아놓은 페이지로, 화면에 나타나는 이미지와 제목을 통해 마음에 드는 API 그림의 돋보기 박스를 클릭하면, 해당 API를 구현할 수 있는 홈페이지로 창이 뜬다. |
| `JavaScript` | 홈페이지를 만들기 위한 간단한 JavaScript 코드를 모아놓은 페이지로, 화면에 나오는 굵은 제목을 클릭하면 관련된 코드가 제목 아래에 나타난다. |
| `Chat bot`   | SPACECODE에서 찾기 어려운 부분이나 궁금한 부분을 chat bot에게 물어봄으로써 사용자들의 다양한 궁금증을 해결할 수 있다. |

<br>

## 03. 초기 디자인 구상
<br>

&nbsp;&nbsp;⭐**개요**

<br>

프론트엔드 개발자들을 위한 코드 모음 사이트로서, CSS, API, JavaScript 등 다양한 코드 예제를 제공한다.

<br>

&nbsp;&nbsp;⭐**목표**

<br>

본 프로젝트는 프론트엔드 개발자를 위한 CSS, API, JavaScript 코드 모음 사이트를 구축하여 프론트엔드 개발자들의 작업 효율성을 향상시키고, 코드를 쉽게 공유하고 활용할 수 있는 플랫폼을 제공하는 것이다.
1. 프론트엔드 개발자 지원: 프론트엔드 개발자들이 자주 사용하는 CSS, API, JavaScript 코드 예제를 제공하여 개발 작업을 더욱 효율적으로 수행할 수 있도록 지원<br><br>
2. 사용자 편의성: 직관적이고 사용하기 쉬운 인터페이스를 제공하여 사용자들이 원하는 코드를 빠르게 찾고 사용할 수 있도록 함<br><br>
3. 코드 업데이트:협업을 통해 코드 모음을 지속적으로 업데이트하고 개선할 수 있는 플랫폼을 구축<br><br>


  
<br>

&nbsp;&nbsp;⭐**디자인**

<br>

**사용성, 직관성, 일관성** 중심의 디자인

1. 사용성 측면에서는, 사용자 경험을 최우선으로 고려하여 누구나 쉽게 이해하고 활용할 수 있는 기능들을 설계함. 복잡한 기능도 간단하고 직관적으로 사용할 수 있도록 디자인하여, 사용자들이 불필요한 학습 없이도 자연스럽게 웹사이트를 이용가능함. <br><br>

2. 직관성은 사용자가 웹사이트를 처음 접했을 때 직관적으로 이해하고 사용할 수 있도록 돕는 중요한 요소이다. 사용자 인터페이스를 설계할 때, 일관된 아이콘과 시각적 요소들을 사용하여 사용자가 혼란 없이 필요한 정보를 찾고, 원하는 작업을 수행할 수 있도록 함.<br><br>

3. 일관성을 유지함으로써, 사용자는 웹사이트의 다른 페이지나 섹션으로 이동할 때에도 일관된 디자인을 경험. 이는 사용자에게 신뢰감을 주고, 편안함을 줌.

<br>

&nbsp;&nbsp;⭐**초기 설정**
![image](https://github.com/koreaXCO/Style-Website-DemoVersion/assets/162940501/fb7a5cb7-bc76-4f8f-bd59-06f8d79d450a)
- 시작화면과 메인화면을 따로 만들어서 시작화면에서 홈페이지의 정체성을 보여주는 이미지로 꾸미기(이떄 애니메이션 추가할 것)
- 인덱스는 CSS / API / Javascript / chat bot 순으로 하기
- css와 API는 갤러리 3X3 갤러리 형식으로 나타내고, JavaScript는 목차형식으로 하기
- css는 정적 이미지였다가, 마우스를 올리면 애니메이션이 동작 되도록 하기
- css 각 이미지를 클릭하면, 해당 애니메이션의 코드를 알려주는 페이지로 이동하기
- API는 해당 코드와 관련된 이미지를 삽입하고, 이미지를 클릭하면 해당 API 코드를 알려주는 페이지로 이동하기 
- JavaScript는 목차를 클릭하면 해당 JS코드를 알려주는 페이지로 이동하기
- chat bot은 □위치선정(MAIN.html의 사이드바 형식)vs(MAIN.html의 다른 세션 형식)<br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; □학습유무(GPT API로 기존의 3.5터보)vs(GPT API 학습 코드 전용봇)<br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; □디자인 구성요소( 채팅 방식 )vs( 안내 방식 )<br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 어떤 걸로 할지 만들면서 논의하기


<br>

## 04. 개발계획/제작과정(시간순)

<br>

*개발기간: 24.05.10~5.28*

<br>

  📑[개발계획](https://github.com/koreaXCO/Style-Website-DemoVersion/wiki/%EA%B0%9C%EB%B0%9C%EA%B3%84%ED%9A%8D)<br>
  📑[제작과정(시간순)](https://github.com/koreaXCO/Style-Website-DemoVersion/wiki/%EC%A0%9C%EC%9E%91%EA%B3%BC%EC%A0%95(%EC%8B%9C%EA%B0%84%EC%88%9C))<br>




<br>


## 05. 개발과정
  📄[*start*](https://github.com/koreaXCO/Style-Website-DemoVersion/wiki/%EA%B0%9C%EB%B0%9C%EA%B3%BC%EC%A0%951-%7C-start) <br>
  📄[*home*](https://github.com/koreaXCO/Style-Website-DemoVersion/wiki/%EA%B0%9C%EB%B0%9C%EA%B3%BC%EC%A0%952-%7C--home)<br>
  📄[*css*](https://github.com/koreaXCO/Style-Website-DemoVersion/wiki/%EA%B0%9C%EB%B0%9C%EA%B3%BC%EC%A0%953-%7C-css)<br>
  📄[*api*](https://github.com/koreaXCO/Style-Website-DemoVersion/wiki/%EA%B0%9C%EB%B0%9C%EA%B3%BC%EC%A0%954-%7C-api)<br>
  📄[*javascript*](https://github.com/koreaXCO/Style-Website-DemoVersion/wiki/%EA%B0%9C%EB%B0%9C%EA%B3%BC%EC%A0%955-%7C-Javascript)<br>
  📄[*chat bot*](https://github.com/koreaXCO/Style-Website-DemoVersion/wiki/%EA%B0%9C%EB%B0%9C%EA%B3%BC%EC%A0%956-%7C-chat-bot)<br>

<br>

## 06. 기여자
@yyj33<br>
@DaeguShiba

📑[역할분담](https://github.com/koreaXCO/Style-Website-DemoVersion/wiki/%EC%97%AD%ED%95%A0%EB%B6%84%EB%8B%B4)<br>

## 07. 브런치관리
💡 Github-flow 방식
![image](https://github.com/koreaXCO/Style-Website-DemoVersion/assets/162940501/7684ad9d-39b9-4bbd-87b0-9e6592ac13ce)
master: 상시배포<br>
feature: 그 이외 모든것(기능 개발,수정,버그 수정 등)

## 08. 라이선스
MIT License

## 09. 참고자료
웹 사이트에 눈을 내려보자. https://youtu.be/3CuUmy7jX6k?si=vSXGLuwPKMPD6BKa <br>
chatGPT 이용. https://chatgpt.com/g/g-FvT4UOsoA-caesgpt?oai-dm=1<br>
브런치관리 이미지. https://blog.hwahae.co.kr/all/tech/9507

