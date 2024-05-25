![image](https://github.com/koreaXCO/Style-Website-DemoVersion/assets/162940501/1f8abdf5-7497-48a8-b1d1-c4a80ae9c84b)

<br>
💫 초기 디자인 <br>
: 틀은 3*3 갤러리 형 그대로 사용<br>
: 마우스를 올리지 않으면 정적 이미지지만, 마우스를 올리면 동적으로 애니메이션이 움직임<br>
: 마우스로 클릭하면 관련된 애니메이션 코드가 나타남.<br>
<br>

💫 이후 변화<br>
: 틀은 3*3 갤러리 형 그대로 사용하지만 마우스를 올리지 않아도 동적으로 애니메이션이 움직이는 것이 사용자가 보기 더 편할거란 생각<br>
: 마우스를 올리면 눈 아이콘이 나타나는데, 그걸 제거하고 오른쪽 아래에 돋보기 모양의 아이콘을 만듦<br>
: 돋보기 아이콘을 누르면 관련된 애니메이션 코드 창이 나타남<br>

<br>

🖥️애니메이션 추가<br>
```
@keyframes zoomInAnimation {
  from {
    transform: scale(0);
  }
  to {
    transform: scale(1);
  }
}

.zoom-in {
  
  width: 150px;
  height: 150px;
  background-image: url('star6.png');
  background-size: cover;
  background-color: transparent;
  animation: zoomInAnimation 5s linear infinite;
  position: absolute;
  top: 15%;
  left: 22%;
  transform: translate(-50%, -50%);
  transform-origin: center center;
  
}

```

이외에도 9가지 애니메이션 코드 삽입

<br>

🖥️돋보기 아이콘 추가<br>
🖥️애니메이션 코드 창<br>

