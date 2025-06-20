# Exception is **_"exceptional event"_**


> [!Note]
> - 프로그램 실행 중 발생하는 이벤트
> -  프로그램 명령어의 정상적인 흐름을 방해
> - 의도한 결과가 아닐 경우 예외를 던지도록 예외 추가
> - 호출 쪽에서 예외 발생시 예외 시 발생 시 수행할 작업 정의


> ![__호출 스택__](https://github.com/kuyeol/agent-platform/blob/24e8341a5f7aae6feb98dcab38e2006e1ed3fa66/minio-storage/img_1.png)

> [!note]
> - 메서드 내에서 오류가 발생하면 메서드는 객체를 생성하여 런타임 시스템에 전달합니다
> - 예외 객체라고 하는 이 객체는 오류에 대한 정보(오류 유형 및 오류 발생 시 프로그램 상태 포함)를 포함합니다
> - 예외 객체를 생성하여 런타임 시스템에 전달하는 것을 예외 발생(throwing)이라고 합니다.
> - 예외가 발생하면 런타임 시스템은 이를 처리할 무언가를 찾으려고 시도합니다
> - 예외를 처리할 수 있는 "무언가"의 집합은 오류가 발생한 메서드에 도달하기 위해 호출된 메서드들의 정렬된 목록입니다.


> ![img_2.png](https://github.com/kuyeol/agent-platform/blob/main/minio-storage/img_2.png)

> [!note]
> - 런타임 시스템은 호출 스택에서 예외를 처리할 수 있는 코드 블록을 포함하는 메서드를 검색합니다.  
> - 이 코드 블록을 예외 처리기 ***Exception Handler*** 라고 합니다
> - 오류가 발생한 메서드 부터 시작하여 메서드가 호출된 역순으로 호출 스택을 탐색합니다.
> - 적절한 처리기를 찾으면 런타임 시스템은 해당 처리기에 예외를 전달합니다
> 발생한 예외 객체의 형식이 처리기가 처리할 수 있는 형식과 일치하면 해당 예외 처리기가 적합한 것으로 간주됩니다.
> 선택된 예외 처리기가 예외를 포착한다고 합니다
> 런타임 시스템이 호출 스택의 모든 메서드를 검색했지만 **적절한 예외 처리기** 를 찾지 못하면 오류가 발생한 스레드가 **종료** 됩니다.
이 스레드가 메인 스레드이면 런타임 시스템(그리고 결과적으로 프로그램)이 종료됩니다.

>  [!important]
> - 정리 : 
>   - 예외 객체 생성 -> 런타임 전달
>   - 예외 발생 시 런타임에서 발생 처리 시도 
>   - 처리 해결 시도(catch) -> 실패(처리메서드없음) -> 에러 
>     - 해당 메서드를 호출한 상위 메서드들로 거슬러 올라가며 진행
>     - 처리 되지 못하면 예외 발생 스레드가 종료 됨
>     - 메인 스레드에서 처리(catch)를 못할 때 경우 프로그램 종료

# 예외 처리 및 요구 사항

1. 예외 발생 구현한 메서드
2. 예외를 처리하는 메서드
   - 사용 방법
     - try - catch : try -> 예외 발생 시 `catch`로 예외를 처리
     - throws - throw : `throws` 메서드 헤더 예외 발생 정의 -> `throw` 바디에 예외 객체 구현
     
> [!note]       
> - Catch 또는 Specify 요구 사항을 준수하지 못하는 코드는 컴파일되지 않습니다.
> - 모든 예외가 Catch 또는 Specify 요구 사항의 적용을 받는 것은 아닙니다.

# 세 가지 종류의 예외

## 1. ***Checked Exception*** 

### ✅ 첫 번째 예외 유형: **확인된 예외**

> [!Note]
> 📘 애플리케이션 외부 요인에 의해 발생하는 예외로, 예상 가능하며, 복구할 수 있음
> - 예상 가능한 예외에 대해 정의하여 복구 처리를 구현 
> - 확인된 예외는 `Catch` 또는 `Specify` 요구 사항을 따릅니다. 
> - `Error`, `RuntimeException`, 및 해당 하위 클래스로 표시된 예외를 ***제외한*** 모든 예외는 확인된 예외입니다
> > 반드시 catch 하거나 throws로 명시해야 하고
> > 컴파일 시점에 체크됨

#### 📌 예시:
- IOException (파일 없음)
- SQLException (DB 연결 실패)
- ClassNotFoundException 등

---

## 2. _**Error**_

### ⛔ 두 번째 예외 유형: **에러**

> 에러는 애플리케이션 **외부의 예외적인 상황** 을 의미하며,
> 애플리케이션이 이를 **예상하거나 복구하기 어려운** 경우가 많습니다.

#### 📌예시:
* 애플리케이션이 파일을 성공적으로 열었지만, **하드웨어나 시스템 문제** 로 인해 읽을 수 없는 경우 → `java.io.IOError` 예외 발생

> 이 경우, 애플리케이션이 **예외를 catch** 해서 사용자에게 알릴 수도 있지만,
> 대부분은 **스택 트레이스를 출력하고 종료하는 것이 자연스러울 수 있음.**

오류는 Catch 또는 Specify 요구 사항의 적용을 받지 않습니다. 오류는 Error및 그 하위 클래스에서 나타나는 예외입니다.

---

### 🏃‍♂️ 세 번째 예외 유형: **런타임 예외(Runtime Exception)**

> [!note]
> - 예상하거나 복구할 수 없음
> - 애플리케이션 **🔄내부에서 발생하는 예외적인 상황**
> - ⚠️ **논리** 오류나 API의 **부적절한 사용** 과 같은 프로그래밍 버그 에 의해 발생.

#### 📌 예시:
- `FileReader` 생성자에 **파일 이름이 null** 로 전달되면
  → `NullPointerException` 발생
  → 애플리케이션이 **catch** 할 수도 있지만,
- 예외 발생의 원인이 된 ***버그를 제거하는 것*** 이 더 합리적일 것.

> `RuntimeException`과 그 하위 클래스들도 **Catch or Specify Requirement의 대상이 아님.**

---

### 🧾 정리: **Unchecked Exception (미확인 예외)**

> **미확인 예외(Unchecked Exception)**
> - **`에러(Error)`**  
> - **`런타임 예외(RuntimeException)`**
 
> [!tip]
> `Catch` 또는 `Specify Requirement`를 적절하게 사용하여 예외 처리
> 일부 프로그래머는 Catch 또는 Specify Requirement를 예외 메커니즘의 심각한 결함으로 간주하고, `Checked` 예외 대신 `Unchecked` 예외를 사용하여 이를 우회합니다. `하지만` 일반적으로 이는 _**권장되지 않음**_.

즉, **try-catch로 반드시 처리하거나 throws로 명시할 필요는 없습니다.**

--- 

### 💡 핵심 요약표

| 예외 종류                         | 대표 클래스                   | 복구 가능성 | 처리 강제 여부   | 예시              |
| ----------------------------- | ------------------------ | ------ | ---------- | --------------- |
| 확인된 예외 (Checked)              | `IOException` 등          | 있음     | ✅ 반드시 처리   | 파일 없음, DB 연결 오류 |
| **에러 (Error)**                | `OutOfMemoryError` 등     | 없음     | ❌ 처리 강제 아님 | 시스템 장애, 메모리 부족  |
| **런타임 예외 (RuntimeException)** | `NullPointerException` 등 | 낮음     | ❌ 처리 강제 아님 | 버그, 잘못된 API 사용  |

---

> [!caution]
> - ❌ 비검사 예외만 `throw` 하는  코드 작성
> - ❌ 모든 예외 하위 클래스가 `RuntimeException`를 상속하도록 구현
> - ❌ 예외를 명시하거나 처리하지 않기 때문에, 예외 발생 상황을 예측하거나 대처하기 어려워짐
> - ❌ `catch` 또는 `specify` 요구 사항의 의도를 벗어남


## 왜 예외를 명시하도록 강제했을까요?

예외는 인터페이스의 일부
메서드 호출자는 발생 가능한 예외를 알고 있어야 처리에 대한 구현이 가능함

이어서 정리 할 내용
- https://dev.java/learn/exceptions/unchecked-exception-controversy/
- https://dev.java/learn/exceptions/throwing/
- https://dev.java/learn/exceptions/catching-handling/
- https://dev.java/learn/exceptions/
예제 코드 , 테스트 코드
- https://docs.oracle.com/javase/tutorial/essential/exceptions/advantages.html

- 가상 스레드
    - https://dev.java/learn/new-features/virtual-threads/

- Gatherer / Gathering the streams 
  - https://cr.openjdk.org/~vklang/Gatherers.html




