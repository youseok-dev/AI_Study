# 📌 Call
Python 에서 함수를 호출하는 방법과 호출 과정을 Memory 관점에서 공부합니다.

<br>
<br>
<br>
<br>
<br>

# 🖥️ Keword
- 함수 호출 과정을 이해하기 위해서는 Code object (코드 객체), Function Object (함수 객체), Function Frame (함수 프레임) 을 먼저 알아야 합니다.

  <br>

  | 구분 | 역할 | 시점 |
  | :--- | :--- | :--- |
  | **Code Object** | ByteCode 와 실행에 필요한 정적 정보 | Compile 시 &emsp; |
  | **Module Object** | Module 의 namespace 를 `__dict__`로 제공 | Compile, import 시 |
  | **__dict__ Object** &emsp; | Module 에 정의된 이름을 Key 로, 해당 객체의 참조를 값으로 저장 &emsp;&emsp;&emsp;&emsp;&emsp; | Module 실행 시 |
  | **Function Object** &emsp; | Function Code Object 와 전역 namespace 참조하는 호출 가능한 객체 &emsp;&emsp;&emsp;&emsp;&emsp; | `def` 문 실행 시 |
  | **Module Frame** | Module 의 최상위 코드를 실행하며, 실행 위치와 평가 스택을 관리 | Module 실행 시 |
  | **Function Frame** | 매개변수, 지역변수, 실행 위치 등 현재 호출 상태 | 함수 호출 시 |

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# 🖥️ Memory 
- C++ 과 마찬가지로 CPython 은 OS 위에서 실행되는 하나의 Process 입니다.
- Python 에는 $`\color{red}{\textbf{Thread 별로 관리하는 Stack 개념의 Frame Stack 영역이 Heap 영역에 할당}}`$ 되어 Stack 처럼 사용됩니다.
- CPython 에 의해 Stack 처럼 관리되고 동작되지만 운영체제가 제공하는 Native Stack 영역 자체는 아닙니다.

  <br>

  <img src="Image/image-1.png" width="60%"> 

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# 🖥️ Call & Return
- 함수 예제 코드를 통해 호출과 회수의 각 단계를 Memory 관점에서 설명합니다.
- 함수 호출, 회수의 단계에는 Module, import, Execution 의 단계도 포함되어 있습니다. 
  
  <br>

  💡 **예제**

  ```python
  main.py

  def add(a, b):
    c = a + b
    return c


  x = 1000
  y = 2000

  result = add(x, y)
  ```

  <br>
  <br>  
  <br>  

  ## 💾 동작 과정
  - 함수 호출 과정의 전 과정을 요약, 설명합니다.
  - $`\color{red}{\textbf{Compile -> Module 실행 -> Function 호출 -> Function 실행 -> Function 반환}}`$ 의 단계로 동작합니다.

    <br>
    
    <img src="Image/image-2.png" width="65%"> <br>   
    $`\color{red}{\textbf{* 1, 2 는 실행 단계 이며}}`$  🔗[Execution](../01_Basic/05_Execution.md)  $`\color{red}{\textbf{단원에서 자세히 설명합니다.}}`$

  <br>
  <br>  
  <br>  
  <br>

  ## 💾 Compile 단계
  - Interpreter 는 소스 코드를 실행하기 전에 ByteCode 를 생성하는 단계인 Compile 단계를 거칩니다.
  - $`\color{red}{\textbf{Source Code (.py) -> Parser -> AST -> Compiler -> Code Object}}`$
  - 예제 코드 전체를 Compile 하면 Module Code Object 와 `add` Function Code Object 가 생성됩니다.

    <br>

    <img src="Image/image-3.png" width="65%">  
  
  <br>
  <br>

  - 중요한 것은 Code Object 에 `a`, `b`, `c` 라는 이름과 필요 Slot 개수는 기록되지만 어떤 객체라 Binding 될지는 결정되지 않은 상태입니다.
  - Code Object 내부에는 다음과 같은 정보가 들어있습니다.

    <br>

    | 멤버 | 역할 |
    | :--- | :--- |
    | **co_code** | 실행 할 ByteCode |
    | **co_consts** | 코드에서 사용하는 상수 객체들의 tuple |
    | **co_names** | 코드에서 사용하는 이름 |
    | **co_varnames** &emsp;&emsp; | 매개변수 및 지역변수 이름 |
    | **co_argcount** | 매개변수 개수 |
    | **co_nlocals** | 지역변수 Slot 개수 |
    | **co_stacksize** | 실행에 필요한 평가 Stack 의 최대 깊이 &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |

  <br>
  <br>  
  <br>  
  <br>

  ## 💾 Module 실행 단계  
  - Compile 이 완료되면 Interpreter 는 Module Code Object 를 이용해서 빈 Module Frame 을 Frame Stack 에 적재합니다.
  - 생성된 $`\color{red}{\textbf{Module Frame 은 Module Code Object 와 \_\_dict\_\_ 객체를 참조}}`$ 합니다.

    <br>            
        
    <img src="Image/image-4.png" width="100%"> <br>
    $`\color{red}{\textbf{* CPython 초기화 단계에서 Module Object 와 \_\_dict\_\_ 객체를 생성하고 Module Object 가 \_\_dict\_\_ 객체를 참조하도록 되어있습니다.}}`$
  
  <br>
  <br>  

  - Interpreter 가 Module 의 최상위 코드를 읽으며 실행중에 `def` 를 만나면 $`\color{red}{\textbf{MAKE\_FUNTION}}`$ 를 통해 Function Object 를 생성합니다.  
  - $`\color{red}{\textbf{STORE\_NAME}}`$ 을 통해 생성된 Function Object 는 \_\_dict\_\_ 객체가 참조하고 Function Object 는 Function Code Object 를 참조합니다.

    <br>       
        
    <img src="Image/image-5.png" width="100%">   
  
  <br>
  <br>

  - 다음 최상위 코드인 x = 1000 코드를 실행합니다.
  - x = 1000 실행하면 Interpreter 는 Module Frame 에서 참조하는 $`\color{red}{\textbf{Module Code Object 의 x 참조를 평가 스택이 참조}}`$ 하도록합니다.
  - 평가 스택이 참조하는 정수 1000 객체를 Module Frame 이 참조하는 \_\_dict\_\_ 객체의 x Slot 이 참조하도록 연결합니다.
  - \_\_dict\_\_ 객체의 x Slot 에 참조가 연결된 뒤에는 Module Frame 의 평가 스택을 초기화합니다.
  - y = 2000 코드도 위의 단계를 거쳐 \_\_dict\_\_ 객체의 y Slot 객체가 정수 2000 객체를 참조하도록 연결하고 평가 스택을 초기화합니다.

    <br>    
        
    <img src="Image/image-6.png" width="100%">

    <br>

    <img src="Image/image-7.png" width="100%">
  
  <br>
  <br>  
  <br>  
  <br>

  ## 💾 Function 호출 단계 
  - 다음 최상위 코드인 result = add(x, y) 를 실행하면 먼저 \_\_dict\_\_ 객체의 add, x, y 참조를 Module Frame 의 평가 스택에 저장합니다.

    <br>    
        
    <img src="Image/image-8.png" width="100%">
  
  <br>  
  <br>

  - 평가 스택에 저장된 후에는 Interpreter 가 Function Frame 을 Python Frame Stack 에 적재합니다.  
  - Interpreter 는 Function Object 와 Function Code Object 정보로 Function Frame 의 Slot 정보들을 구성하고 참조를 저장합니다.
  - 다음 단계로 $`\color{red}{\textbf{Module Frame 의 평가 스택의 Parameter x, y 의 참조를 Function Frame 의 a, b Slot 에 저장}}`$ 합니다.

    <br>   
        
    <img src="Image/image-9.png" width="100%">
  
  <br>
  <br>  
  <br>  
  <br>

  ## 💾 Function 실행 단계 

  - Parameter x, y 값을 Function Frame 에 갱신 후에 Function Code Object 를 통해 함수 본문을 실행하게 됩니다.
  - 먼저 Function Frame 의 a, b 의 값을 $`\color{red}{\textbf{LOAD\_FAST a, LOAD\_FAST b}}`$ 를 통해 Function Frame 의 평가 스택이 참조 하도록 합니다. 
  - a, b 가 참조하는 객체를 평가 스택이 참조하면 $`\color{red}{\textbf{BINARY\_OP +}}`$ 를 통해 a + b 연산 계산 후 평가 스택이 참조 하도록 합니다.
  - 평가 스택에서 참조하는 연산된 객체를 $`\color{red}{\textbf{LOAD\_FAST c}}`$ 를 통해 Function Frame 의 c Slot 이 참조하도록 합니다.

    <br>
    
    <img src="Image/image-10.png" width="100%">
  
  <br>
  <br>  
  <br>  
  <br>

  ## 💾 Function 반환 단계 

  - 다음 최상위 코드인 return c 가 실행되면 $`\color{red}{\textbf{RETURN\_VALUE}}`$ 를 통해 반환 값을 확보합니다.
  - 반환 값은 Interpreter 의 C 지역변수 영역에 저장되고 Function Frame 은 Python Frame Stack 에서 제거됩니다.

    <br>
    
    <img src="Image/image-11.png" width="100%">

  <br>
  <br>

  - C 지역변수 영역에 저장된 반환 값은 Module Frame 의 평가 스택이 참조하도록 합니다.
  - 평가 스택이 참조한 후에는 C 지역변수에 저장한 반환 값은 제거합니다.
    
    <br>
    
    <img src="Image/image-12.png" width="100%">
  
  <br>
  <br>

  - STORE_NAME result 를 통해 Module Frame 의 평가 스택에 저장된 정수 3000 객체를 \_\_dict\_\_ 객체의 result Slot 이 참조하도록 합니다.
  - result Slot 참조가 갱신되면 Module Frame 의 평가 스택이 초기화되며 함수 호출, 반환 과정은 끝이 납니다.

    <br>
    
    <img src="Image/image-13.png" width="100%">

    <br>
    
    <img src="Image/image-14.png" width="100%">
    