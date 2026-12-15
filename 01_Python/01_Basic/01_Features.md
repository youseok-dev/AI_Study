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
- C++ 은 컴파일때 선언된 변수의 Type 이 결정되고 Python 은 $`\color{red}{\textbf{실행 중에 변수의 Type 이 결정}}`$ 됩니다.
- C++ 에서 int 로 선언한 변수는 다른 int 로 저장 가능하지만 다른 Type 의 변수를 저장하지 못합니다.
- Python 에서 int 로 선언한 변수를 실행 중에 다른 Type 의 변수로 저장 할 수 있습니다.

  <br>

  💡 **C++**

  ```cpp      
  #include <string>

  int Num = 10;

  Num = 20;                   
  Num = string{"Hello"};  // 컴파일 오류
  ```

  <br>

  💡 **Python**

  ```python
  value = 10
  print(type(value)) 

  value = "Hello"
  print(type(value))  
  ```

  ```text
  실행 결과

  <class 'int'>
  <class 'str'>
  ```

<br>
<br>
<br>
<br>
<br>

# :book: Reference
- C++ 은 `=` 를 통해 기본적으로 새로운 변수에 기존 변수의 `값` 을 복사하지만 Python 에서는 같은 객체를 가르키게 됩니다.
- 즉, C++ 은 `=` 를 통해 개별 객체에 값을 할당하는 것이고 Python 은 $`\color{red}{\textbf{같은 객체를 가르키는 변수}}`$ 가 되는 것입니다.

  <br>

  💡 **C++**

  ```cpp      
  #include <print>
  #include <vector>

  vector<int> Arr_1 = { 1, 2 };
  vector<int> Arr_2 = Arr_1;

  Arr_1.push_back(3);

  std::println("{}", Arr_1);
  std::println("{}", Arr_2);  
  ```

  ```text
  실행 결과

  [1, 2, 3]
  [1, 2]
  ```

  <br>

  💡 **Python**

  ```python
  a = [1, 2]
  b = a

  print(a is b)  

  # a, b 같은 객체에 원소 추가
  b.append(3)

  print(a)     

  # b 가 다른 객체 참조
  b = [99]

  print(a)      
  print(b)      
  ```

  ```text
  실행 결과

  True
  [1, 2, 3]  
  [1, 2, 3]  
  [99]  
  ```

<br>
<br>
<br>
<br>
<br>

# :book: Execution
- C++ 은 전처리 -> 컴파일 -> 어셈블리 -> 링커 -> 실행 단계를 거쳐 코드를 실행합니다.
- Python 은 python.exe -> CPython 컴파일 -> ByteCode -> Interpreter 단계를 거쳐 코드를 실행합니다.

```mermaid
sequenceDiagram
    participant S as 셸
    participant G as g++ 드라이버
    participant L as 링커
    participant O as OS / CPU

    rect rgb(234, 242, 255)
        S->>G: g++ app.cpp -o app
        Note over G: 전처리 → 컴파일 → 어셈블
        Note over G: 오브젝트 코드 생성 (.o)
        G->>L: 링크 요청 (.o 등)
        L-->>G: 실행 파일 app 생성
    end

    S->>O: ./app 실행 요청
    Note over O: 로더가 적재 → CPU가 실행
```