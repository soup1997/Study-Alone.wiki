# VScode Markdown Editor
[[M1] 무료 마크다운 편집기 VS code 세팅](https://velog.io/@xangj0ng/M1-%EB%AC%B4%EB%A3%8C-%EB%A7%88%ED%81%AC%EB%8B%A4%EC%9A%B4-%ED%8E%B8%EC%A7%91%EA%B8%B0-VS-code-%EC%84%B8%ED%8C%85)

# VScode 마크다운 이미지 넣기
[vscode 마크다운 이미지 쉽게 넣기](https://blue-mina.tistory.com/131#:~:text=VSCode%20%EB%A7%88%ED%81%AC%EB%8B%A4%EC%9A%B4%EC%97%90%20%EC%89%BD%EA%B2%8C%20%EC%9D%B4%EB%AF%B8%EC%A7%80%20%EB%84%A3%EA%B8%B0,-VSCode%20%EB%A7%88%ED%81%AC%EB%8B%A4%EC%9A%B4&text=%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%A5%BC%20%EB%B3%B5%EC%82%AC%ED%95%9C%20%EB%92%A4,%EC%9C%84%EC%9D%98%20%EC%9D%B4%EB%AF%B8%EC%A7%80%EC%B2%98%EB%9F%BC%20%EB%82%98%ED%83%80%EB%82%9C%EB%8B%A4.&text='Paste%20Image'%EB%A5%BC%20%EC%84%A4%EC%B9%98%ED%95%98%EA%B3%A0,Alt%20%2B%20V%20%EB%A5%BC%20%EB%88%84%EB%A5%B4%EB%A9%B4%20%EB%90%9C%EB%8B%A4.)

# Python 이름 순으로 정렬
```python
import os
import natsort

a = os.listdir('data')
print(natsort.natsorted(os.listdir('data')))

# a = os.listdir('data') print(sorted(a)) 이렇게 할 경우 1 다음에 2가 아닌 10, 11이 먼저 오는 문제 발생함
```
