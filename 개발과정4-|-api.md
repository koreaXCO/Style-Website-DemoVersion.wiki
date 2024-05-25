![image](https://github.com/koreaXCO/Style-Website-DemoVersion/assets/162940501/ba32ae2d-5337-4743-9dfe-3eca7dfa5fb3)
<br>
💫 초기 디자인 <br>
: 틀은 3*3 갤러리 형 그대로 사용<br>
: 해당 코드와 관련된 정적 이미지 삽입<br>
: 이미지 클릭시 관련된 코드를 보여줌<br>

<br>

💫 이후 변화<br>
: 마우스를 올리면 눈 아이콘이 나타나는데, 그걸 제거하고 오른쪽 아래에 돋보기 모양의 아이콘을 만듦<br>
: 돋보기 아이콘 박스를 누르면 관련된 코드의 하이퍼링크창이 나타남<br>

<br>

🖥️ 하이퍼링크창 <br>
.js

```
 //하이퍼링크창 KakaoMapAPI(icon)
  document.addEventListener('DOMContentLoaded', function() {
    var searchIcon = document.getElementById('search-icon-api1');
  
    searchIcon.addEventListener('click', function() {
      var width = 600; // 팝업 창의 너비
      var height = 400; // 팝업 창의 높이
      var left = (screen.width / 2) - (width / 2);
      var top = (screen.height / 2) - (height / 2);
  
      window.open(
        'https://apis.map.kakao.com/web/sample/markerWithCustomOverlay/', // 팝업에 표시할 페이지의 URL
        'KakaoMapAPI(icon)', // 팝업 창의 이름
        'width=' + width + ',height=' + height + ',top=' + top + ',left=' + left + ',scrollbars=yes'
      );
    });
  });
```

<br>

.html

```
<li class="project-item  active" data-filter-item data-category="kakao_api">
              <a href="#">

                <figure class="project-img">
                  <div class="project-item-icon-box" id = search-icon-api1>
                    <ion-icon name="search"></ion-icon>
                  </div>

                  <img src="./assets/images/카카오지도아이콘.png" alt="kakao_api" loading="lazy">
                </figure>

                <h3 class="project-title">KakaoMapAPI(icon)</h3>

                <p class="project-category">KAKAO_API</p>

              </a>
            </li>

```
