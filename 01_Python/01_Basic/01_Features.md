# :pushpin: Features

Python 과 C++ 의 대표적인 차이점과 특징을 소개합니다.

<br>

## :book: 들여쓰기
- C++ 에서는 중괄호 { } 로 함수, if, for 의 몸체를 구분하고 Python 은 **줄 앞의 들여쓰기 깊이**로 어느 블록에 속하는지 결정합니다.
- 들여쓰기 한 단계가 달라지면 의도하지 않은 결과물이 실행될 수 있습니다.

  <br>

  ```python
  for hp in [100, 0]:
      if hp > 0:
          print("생존")
      print("플레이어 확인 끝")

  print("전체 확인 끝")
  ```

