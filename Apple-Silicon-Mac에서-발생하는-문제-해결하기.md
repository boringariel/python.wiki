# MediaPipe 문제 해결하기
---
파이썬(Python)에서 손쉽게 이미지 인식 및 모션캡쳐를 이용할 수 있게 해주는 패키지로 미디어파이프(MediaPipe)가 있습니다. 그런데, 미디어파이프를 애플 실리콘(Apple Silicon, M1 또는 이후 출시된 칩셋) 맥에서 사용할 경우 에러가 발생하는 상황이 있는데요, 이 문제를 해결하기 위해서는 파이썬 버전에 따라 다른 방식으로 미디어파이프를 설치해 줘야 합니다.  
</p></br></br>

## 파이썬 버전 3.8 이상인 경우
```$pip3 install mediapipe-silicon```
</p>
위 명령어를 이용해 미디어파이프 애플 실리콘 버전을 설치해준 뒤 이용하면 됩니다.  
</p></br></br>

## 파이썬 버전 3.8 미만인 경우
```
$pyenv global 3.10.6
$pip3 install mediapipe
```
</p>
위 명령어를 이용해 미디어파이프를 pyenv 3.10.6버전 이상에서 설치해 주시면 됩니다.  
</p></br></br>

* source: https://theoldface-dev.tistory.com/38
