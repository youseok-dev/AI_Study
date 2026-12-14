# :pushpin: Features
Python 과 C++ 의 대표적인 차이점과 특징을 소개합니다.

<br>
<br>
<br>
<br>
<br>

# :book: 들여쓰기
- C++에서는 중괄호 `{ }`로 함수, `if`, `for`의 몸체를 구분하고 Python은 <strong style="color: #ff5c5c">줄 앞의 들여쓰기 깊이</strong>로 어느 블록에 속하는지 결정합니다.
- 들여쓰기 한 단계가 달라지면 의도하지 않은 결과물이 실행될 수 있습니다.
  
  <br>

  💡 **C++**

  ```cpp
  void PrintHello()
  {
      std::cout << "Hello" << endl;
  }
  ```