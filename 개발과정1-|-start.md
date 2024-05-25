![image](https://github.com/koreaXCO/Style-Website-DemoVersion/assets/162940501/dd9855a3-d422-423f-a457-122af634de27)
<br>
1. 초기 디자인 <br>
: 라이트모드와 다크모드를 만들예정이었음. 라이트모드에서는 바다 위 구름에서 비가 내리면 아래 바다에 쌓이는 느낌으로 만들고, 다크모드에서는 바다 위 달이 있고 하늘에서 별이 떨어져 바다에 쌓이는 느낌으로 만들 예정이었음.

<br>

2. 이후 변화<br>
: 뒷 배경에 css,javascript,api 가 떨어지도록 만들었고 중간에 관련된 이미지와 버튼을 넣기로 함<br>
: 여기에 3D 카드를 삽입해 조금 더 입체적인 느낌을 줌<br>

<br>


🖥️ 뒷 배경 글자 내리는 코드

.css

```
.snowflake {
    width: 30px;
    height: 10px;
    color: rgb(253, 253, 253);
    position: absolute;
    top: -8px;
    animation: fall 10s linear;
}

@keyframes fall{
    from {
        transform: translateY(-10vh);
    }
    to {
        transform: translateY(100vh);
        opacity: 0;
    }
}
```






.js
```

const MIN_DURATION = 10;

const body = document.querySelector("body");

function makeSnowflake(name){
    const snowflake = document.createElement("div");
    const delay = Math.random() * 10;
    const initialOpacity = Math.random();
    const duration = Math.random()*20 + MIN_DURATION;

    snowflake.classList.add("snowflake");
    snowflake.style.left = `${Math.random()*window.innerWidth}px`;
    snowflake.style.animationDelay = `${delay}s`;
    snowflake.style.opacity = initialOpacity;
    snowflake.style.animation = `fall ${duration}s linear`;

    snowflake.innerText = name; // 이름 설정

    body.appendChild(snowflake);

    setTimeout(() => {
        body.removeChild(snowflake);
    }, (duration + delay) * 1000);
}

for (let index=0; index<50; index++){
    setTimeout(() => {
        makeSnowflake('CSS');
        makeSnowflake('JavaScript');
        makeSnowflake('API');
    }, 500*index);
}
```

<br>
🖥️ 3D 카드 구현
.css

```
.container {
    width: 220px;
    height: 310px;
    position: absolute;
    top: 55%;
    left: 50%;
    transform: translate(-50%, -50%);
}
  .card {
    width: 220px;
    height: 310px;
    background-image: url(../images/spaceman.png);
    background-size: cover;
    box-shadow: 0 0 10px rgba(255, 255, 255, 0.5); /* 여기에 box-shadow 속성 추가 */
}

```

.js

```
var container = document.querySelector('.container')
var card = document.querySelector('.card')

container.addEventListener('mousemove', function(e){
    var rect = container.getBoundingClientRect();
    var x = e.clientX - rect.left;
    var y = e.clientY - rect.top;

    var rotateY = -1/5 * x + 20;
    var rotateX = 4/30 * y - 20;
    card.style = `transform : perspective(350px) rotateX(${rotateX}deg) rotateY(${rotateY}deg)`;
})

container.addEventListener('mouseout', function(){
    card.style = 'transform : perspective(350px) rotateY(0deg) rotateX(0deg)';
})

```