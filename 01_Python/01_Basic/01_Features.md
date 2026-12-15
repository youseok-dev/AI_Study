# :pushpin: Features
Python 과 C++ 의 대표적인 차이점과 특징을 소개합니다.

<br>
<br>
<br>
<br>
<br>

# :book: 쓰기
- C++ 에서는 중괄호 `{ }`로 함수, `if`, `for`의 몸체를 구분하고 Python 은 $`\color{red}{\textbf{줄 앞의 들여쓰기 깊이}}`$ 로 어느 블록에 속하는지 결정합니다.
- C++ 에서는 함수명, 변수명을 단어 단위로 첫글자를 대문자로 표기하고, Python 은 $`\color{red}{\textbf{소문자로 표기}}`$ 하고 단어사이에 `_` 추가해서 구분합니다.
  
  <br>

  💡 **C++**

  ```cpp
  void PrintHello(int Num)
  {
      if(Num > 5)
      {
          std::cout << "Hello" << std::endl;
          return;
      }
      
      std::cout << "Bye" << std::endl;
  }
  
  int main()
  {
      PrintHello(1);    
      PrintHello(6);    
  }

  ```

  ```text
  실행 결과
  
  Bye
  Hello
  ```
  <br>

  💡 **Python**

  ```python
  def print_hello(num):        
      if num > 5:
          print("Hello")
          return
      
      # 여기까지가 함수의 코드
      print("Bye") 

  print_hello(1)
  print_hello(6)
  ```

  ```text
  실행 결과

  Bye
  Hello
  ```

<br>
<br>
<br>
<br>
<br>

# :book: Dynamic Typing
- C++