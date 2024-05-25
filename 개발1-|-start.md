![image](https://github.com/koreaXCO/Style-Website-DemoVersion/assets/162940501/dd9855a3-d422-423f-a457-122af634de27)

🖥️ 뒷 배경 글자 내리는 코드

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
}```