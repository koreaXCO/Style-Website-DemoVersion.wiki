![image](https://github.com/koreaXCO/Style-Website-DemoVersion/assets/162940501/dd9855a3-d422-423f-a457-122af634de27)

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