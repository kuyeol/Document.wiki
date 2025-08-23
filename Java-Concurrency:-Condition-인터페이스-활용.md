# Java Concurrency: `Condition` 인터페이스

> [!note]
> `Condition`은 `Object`의 고유 모니터 메서드(`wait`, `notify`, `notifyAll`)를 별도의 객체로 분리하여, 하나의 `Lock` 객체에서 여러 개의 "조건 대기열(wait-set)"을 가질 수 있도록 지원하는 고급 동기화 도구입니다. 이를 통해 `synchronized` 대신 `Lock`을, 모니터 메서드 대신 `Condition`을 사용하여 더 세밀하고 유연한 스레드 제어가 가능해집니다.

## 1. 핵심 개념

-   **조건 대기열 (Condition Queue)**: `Condition`은 "조건 변수"라고도 불리며, 특정 조건이 충족될 때까지 스레드를 일시 중지(`await`)시키고, 다른 스레드가 조건 충족을 알리면(`signal`) 실행을 재개하는 메커니즘을 제공합니다.
-   **Lock과의 연동**: `Condition` 객체는 반드시 특정 `Lock` 인스턴스와 바인딩되어 사용됩니다. `Condition`의 메서드를 호출하려면 해당 `Lock`을 먼저 획득해야 합니다.
-   **원자적 락 해제**: 스레드가 대기 상태에 들어가면, `Object.wait()`처럼 보유하고 있던 `Lock`을 원자적으로 해제하고 스레드를 정지시킵니다. 메서드에서 반환될 때는 반드시 `Lock`을 다시 획득한 상태가 보장됩니다.

## 2. 사용법: 유한 버퍼(Bounded Buffer) 예제

`Condition`의 대표적인 활용 사례는 **생산자-소비자 패턴**입니다. 아래 예제는 두 개의 `Condition`을 사용하여 버퍼가 가득 찼을 때(notFull)와 비어있을 때(notEmpty)를 각각 다른 대기열에서 관리합니다.

```java
class BoundedBuffer<E> {
    final Lock lock = new ReentrantLock();
    // 버퍼가 가득 차지 않았음을 나타내는 Condition
    final Condition notFull = lock.newCondition();
    // 버퍼가 비어있지 않음을 나타내는 Condition
    final Condition notEmpty = lock.newCondition();

    final Object[] items = new Object;
    int putptr, takeptr, count;

    // 생산자 메서드
    public void put(E x) throws InterruptedException {
        lock.lock();
        try {
            // 버퍼가 가득 차 있으면 notFull 조건에서 대기
            while (count == items.length) {
                notFull.await();
            }
            items[putptr] = x;
            if (++putptr == items.length) putptr = 0;
            ++count;
            // 아이템이 추가되었으므로, notEmpty 조건에서 대기 중인 스레드를 깨움
            notEmpty.signal();
        } finally {
            lock.unlock();
        }
    }

    // 소비자 메서드
    public E take() throws InterruptedException {
        lock.lock();
        try {
            // 버퍼가 비어 있으면 notEmpty 조건에서 대기
            while (count == 0) {
                notEmpty.await();
            }
            E x = (E) items[takeptr];
            if (++takeptr == items.length) takeptr = 0;
            --count;
            // 아이템이 제거되었으므로, notFull 조건에서 대기 중인 스레드를 깨움
            notFull.signal();
            return x;
        } finally {
            lock.unlock();
        }
    }
}
```
> [!caution]
> 참고: 실제 개발에서는 `java.util.concurrent.ArrayBlockingQueue` 클래스가 이 기능을 이미 제공하므로 직접 구현할 필요는 거의 없습니다.

## 3. 주요 메서드 상세 설명

### 3.1. 대기(await) 메서드

#### await()
- 현재 스레드를 `signal` 또는 `interrupt`될 때까지 무기한 대기시킵니다.
- 깨어나는 조건:
  - 다른 스레드가 `signal()` 또는 `signalAll()` 호출
  - 다른 스레드가 현재 스레드를 interrupt
  - 허위 각성(Spurious Wakeup) 발생
- 예외: 대기 중 인터럽트가 발생하면 `InterruptedException`을 던지고, 인터럽트 상태는 해제됩니다.

#### awaitUninterruptibly()
- `signal`될 때까지 인터럽트를 무시하며 무기한 대기합니다.
- 깨어나는 조건:
  - 다른 스레드가 `signal()` 또는 `signalAll()` 호출
  - 허위 각성(Spurious Wakeup) 발생
- 인터럽트 처리: 대기 중 인터럽트가 발생해도 무시하며, 메서드 반환 후에도 스레드의 인터럽트 상태는 유지됩니다.

#### awaitNanos(long nanosTimeout)
- 지정된 시간(나노초) 동안 대기하며, `signal`, `interrupt`, 또는 타임아웃 시 깨어납니다.
- 반환 값:
  - > 0: 남은 대기 시간 (타임아웃 전에 깨어남)
  - <= 0: 타임아웃 발생
- 사용 패턴: while 루프 내에서 남은 시간을 계산하며 반복적으로 호출하는 데 유용합니다.

#### await(long time, TimeUnit unit)
- `awaitNanos`와 유사하지만, 반환 값이 boolean입니다.
- 반환 값:
  - `true`: `signal` 또는 허위 각성으로 깨어남
  - `false`: 타임아웃으로 깨어남
- 예외: 대기 중 인터럽트 발생 시 `InterruptedException`을 던집니다.

#### awaitUntil(Date deadline)
- 지정된 **절대 시각(deadline)**까지 대기합니다.
- 반환 값:
  - `true`: `signal` 또는 허위 각성으로 깨어남
  - `false`: 데드라인이 지나 깨어남
- 예외: 대기 중 인터럽트 발생 시 `InterruptedException`을 던집니다.

### 3.2. 알림(signal) 메서드

- **signal()**  
  - 대기 중인 스레드 중 하나를 깨웁니다. 어떤 스레드가 선택될지는 보장되지 않습니다.
- **signalAll()**  
  - 대기 중인 모든 스레드를 깨웁니다. 깨어난 스레드들은 Lock을 획득하기 위해 경쟁하며, 한 번에 하나씩 순차적으로 실행됩니다.

## 4. 핵심 구현 고려사항

### 허위 각성 (Spurious Wakeup)
- 스레드는 `signal`이나 `interrupt` 없이도 "허위로" 깨어날 수 있습니다.
- 해결책: `await` 호출은 반드시 조건을 검사하는 while 반복문 안에서 사용해야 합니다.

```java
// 올바른 사용법
while (!condition) {
    condition.await();
}
```
## 6. 심화 주제 (Advanced Topics)

### 6.1. Condition vs. Object.wait/notify 상세 비교
Condition은 Object의 고유 모니터 방식보다 훨씬 더 강력하고 유연한 기능을 제공합니다.

| 기능 | Object Monitor (wait/notify) | Condition Interface |
|------|-----------------------------|-------------------|
| 락(Lock) | `synchronized` 키워드 (객체 고유 락) | Lock 구현체 (`ReentrantLock` 등) |
| 조건 대기열 | 객체당 하나의 wait-set | Lock당 여러 개의 Condition 객체 생성 가능 |
| 유연성 | 낮음 (단일 조건만 관리 가능) | 높음 (다중 조건을 분리하여 정교하게 관리) |
| 인터럽트 처리 | `wait()`는 `InterruptedException` 발생 | `await()`, `awaitUninterruptibly()` 등 세분화된 제어 제공 |
| 시간 제한 대기 | `wait(long timeout)` | `awaitNanos`, `awaitUntil` 등 정밀한 시간 제어 가능 |
| 공정성(Fairness) | JVM 스케줄러에 의존 (보장 안 됨) | `ReentrantLock(true)` 사용 시 공정한 락 획득 및 signal 처리 경향 |

### 6.2. signal() vs signalAll(): 언제 무엇을 써야 할까?
잘못된 선택은 프로그램의 교착 상태(deadlock)나 성능 저하를 유발할 수 있으므로 신중하게 결정해야 합니다.

**signal()을 사용해도 안전한 경우**  
다음 두 가지 조건을 모두 만족할 때 signal()을 사용하는 것이 효율적입니다.

1. **동일 조건 대기**: 해당 Condition의 대기열에 있는 모든 스레드가 동일한 조건을 기다리고 있을 때.
2. **단일 상태 만족**: signal()을 호출하는 스레드가 대기 중인 스레드 중 하나만 만족시킬 수 있는 상태 변경을 일으켰을 때.  
   - 예: 버퍼에 아이템 하나를 추가하고 소비자 하나를 깨우는 경우  

**장점:** 불필요한 스레드 경쟁을 줄여 컨텍스트 스위칭 오버헤드를 최소화하므로 성능상 이점이 있습니다.

**signalAll()을 사용해야 하는 경우**  
다음과 같은 경우에는 signalAll()을 사용하는 것이 더 안전합니다.

1. **다른 조건을 기다리는 스레드가 섞여 있을 때**  
   - 하나의 Condition에서 여러 스레드가 각기 다른 조건이 충족되기를 기다릴 때  
   - signal()이 엉뚱한 스레드를 깨우면 **신호 가로채기(signal hijacking)**가 발생하여 프로그램이 멈출 수 있음
2. **상태 변경으로 여러 스레드가 동시에 진행 가능할 때**  
   - 여러 스레드가 기다리던 조건이 한 번에 충족될 때  
   - 예: "게이트 열림"과 같은 상태 변경

**결론:** 안전성을 최우선으로 고려한다면 signalAll()을 사용하는 것이 더 견고한 선택입니다. 성능 최적화가 반드시 필요한 특정 시나리오에서만 signal() 사용을 신중하게 고려해야 합니다.

### 6.3. 공정성 정책(Fairness Policy)과 Condition
- **ReentrantLock**은 생성자에서 공정성 정책을 설정할 수 있습니다 (`new ReentrantLock(true)`).

**공정성 락 (Fair Lock)**  
- 락을 기다리는 시간이 가장 긴 스레드에게 우선적으로 락을 부여  
- Condition에 미치는 영향: signal() 호출 시, Condition 대기열에서 가장 오래 기다린 스레드를 깨우는 경향  
- 100% 보장은 아님; Lock의 공정성과 Condition 대기열은 독립적일 수 있음

**비공정성 락 (Non-fair Lock - 기본값)**  
- 락 획득 순서 보장 안 됨  
- 성능은 일반적으로 더 좋음

### 6.4. 다른 동시성 유틸리티와의 관계
- Condition은 매우 유연하지만, 특정 시나리오에서는 더 특화된 고수준 유틸리티 사용이 더 간단하고 안전할 수 있음

1. **Semaphore**: 특정 개수의 리소스 접근 제어  
   - Condition과 Lock으로 구현 가능하지만, Semaphore가 더 직관적
2. **CountDownLatch / CyclicBarrier**: 여러 스레드가 특정 지점에서 동시에 대기 또는 시작  
   - Condition으로도 구현 가능하지만, 해당 유틸리티들이 더 특화되고 편리

- **정리:** Condition은 가장 유연하고 저수준 동기화 도구 중 하나이며, 다른 고수준 동시성 유틸리티의 내부 구현 기반이 되기도 합니다.


---

# Condition

`Condition`은 `Object`의 모니터 메서드들
(`wait()`, `notify()`, `notifyAll()`)을 별도의 객체로 분리하여
**하나의 객체에서 여러 개의 wait-set을 가질 수 있도록** 해준다.
이는 `synchronized` 대신 `Lock`을,
그리고 모니터 메서드 대신 `Condition`을 사용하게끔 한다.

---

## 개념

* `Condition`은 **condition queue(조건 대기열)** 또는 **condition variable(조건 변수)** 라고도 불린다.
* 한 스레드가 특정 조건이 충족될 때까지 **실행을 일시 중지(wait)** 하고,
  다른 스레드가 해당 조건이 만족되었음을 알리면 실행을 재개할 수 있다.
* `Condition`은 반드시 어떤 형태의 **Lock**과 함께 사용되어야 한다.
* 대기 중에는 `Object.wait()`처럼 **락을 원자적으로 해제하고 스레드를 정지**한다.

---

## 사용법

특정 `Lock` 인스턴스에서 `newCondition()` 메서드를 호출하면
해당 락과 바인딩된 `Condition` 객체를 얻을 수 있다.

예시: **Bounded Buffer (유한 버퍼)**

```java
class BoundedBuffer<E> {
  final Lock lock = new ReentrantLock();
  final Condition notFull  = lock.newCondition();
  final Condition notEmpty = lock.newCondition();

  final Object[] items = new Object[100];
  int putptr, takeptr, count;

  public void put(E x) throws InterruptedException {
    lock.lock();
    try {
      while (count == items.length)
        notFull.await();
      items[putptr] = x;
      if (++putptr == items.length) putptr = 0;
      ++count;
      notEmpty.signal();
    } finally {
      lock.unlock();
    }
  }

  public E take() throws InterruptedException {
    lock.lock();
    try {
      while (count == 0)
        notEmpty.await();
      E x = (E) items[takeptr];
      if (++takeptr == items.length) takeptr = 0;
      --count;
      notFull.signal();
      return x;
    } finally {
      lock.unlock();
    }
  }
}
```

⚠️ 실제로는 `ArrayBlockingQueue` 클래스가 이 기능을 제공하므로 직접 구현할 필요는 없다.

---

## 특징

* `Condition` 구현체는 `Object` 모니터 메서드와 **다른 동작 및 의미**를 가질 수 있다.
  예: 알림 순서를 보장하거나, 락 없이도 알림 가능.
* `Condition` 객체 자체도 `synchronized` 블록에서 사용할 수 있지만,
  `Lock`과는 아무런 관계가 없으므로 혼동을 피하기 위해 권장되지 않는다.

---

## 구현 고려사항

* **Spurious Wakeup(허위 웨이크업)** 가능성이 있다.
  따라서 항상 조건을 확인하는 **while 루프 안에서 대기**해야 한다.

* `Condition` 대기 방식:

  1. **Interruptible (인터럽트 가능)**
  2. **Non-interruptible (인터럽트 불가)**
  3. **Timed (시간 제한 대기)**

  → 플랫폼에 따라 성능과 구현 난이도가 다르다.

* 인터럽트는 일반적으로 **취소 의미**를 가지므로,
  구현체는 정상 반환보다 **인터럽트에 우선 응답**할 수 있다.

---

## 요약

* `Condition` = `Lock`과 함께 사용하는 고급 동기화 도구
* `wait()/notify()`를 대체하며, 더 세밀한 제어 가능
* 항상 조건 확인을 **반복문 안에서** 수행해야 함
* 구현체마다 동작이 다를 수 있으므로 반드시 문서를 확인할 것

---



# `Condition.await()`

현재 스레드를 **signal** 또는 **interrupt** 될 때까지 대기시킨다.
이때, 해당 `Condition`과 연결된 **락이 원자적으로 해제**되고,
스레드는 스케줄링에서 제외되어 휴면 상태가 된다.

---

## 스레드가 깨어나는 경우

스레드는 다음 네 가지 중 하나의 경우에 깨어날 수 있다:

1. 다른 스레드가 `signal()` 호출 → 현재 스레드가 선택됨
2. 다른 스레드가 `signalAll()` 호출
3. 다른 스레드가 현재 스레드를 **interrupt** 함 (인터럽트 지원 시)
4. **Spurious Wakeup (허위 웨이크업)** 발생

---

## 특징

* 메서드가 반환되기 전에, 스레드는 반드시 **락을 다시 획득**한다.
* 반환 시, 스레드는 해당 락을 **보유 중임이 보장**된다.

---

## 예외 발생 조건

* 현재 스레드가 메서드 진입 시 이미 **인터럽트 상태**였다면
* 대기 중 인터럽트를 받았을 때 (인터럽트 지원 시)

→ `InterruptedException` 이 발생하며, 스레드의 인터럽트 상태는 **해제됨**

⚠️ 첫 번째 경우(진입 시 인터럽트 상태)는 락 해제 이전에 인터럽트가 확인되는지는 **명세되지 않음**

---

## 구현 고려사항

* `await()` 호출 시 스레드는 반드시 **락을 보유 중**이어야 한다.

  * 그렇지 않으면 보통 `IllegalMonitorStateException` 같은 예외 발생 (구현체 문서 확인 필요).
* 구현은 `signal`보다 **interrupt 처리**를 우선할 수 있다.

  * 이 경우, 해당 신호는 다른 대기 스레드에게 전달되어야 한다.

---

👉 요약하면:

* `await()` = **락 해제 + 대기 → signal/interrupt → 락 재획득 후 복귀**
* **InterruptedException** 발생 가능
* 항상 **락을 가진 상태**에서 호출해야 함

---



---

# `Condition.awaitUninterruptibly()`

현재 스레드를 **signal 될 때까지 무기한 대기**시킨다.
이때, 해당 `Condition`과 연결된 **락은 원자적으로 해제**되고,
스레드는 스케줄링에서 제외되어 휴면 상태가 된다.

---

## 스레드가 깨어나는 경우

스레드는 다음 세 가지 중 하나의 경우에 깨어날 수 있다:

1. 다른 스레드가 `signal()` 호출 → 현재 스레드가 선택됨
2. 다른 스레드가 `signalAll()` 호출
3. **Spurious Wakeup (허위 웨이크업)** 발생

---

## 특징

* 메서드가 반환되기 전에, 스레드는 반드시 **락을 다시 획득**한다.
* 반환 시, 스레드는 해당 락을 **보유 중임이 보장**된다.

---

## 인터럽트 처리

* 이 메서드는 **인터럽트를 무시**한다.
* 스레드가 **대기 진입 시 인터럽트 상태**여도 계속 대기한다.
* 대기 중에 인터럽트를 받아도 즉시 반응하지 않고 **signal 될 때까지 대기 유지**한다.
* 단, 반환 후 스레드의 **인터럽트 상태는 그대로 유지**된다.

---

## 구현 고려사항

* `awaitUninterruptibly()` 호출 시 스레드는 반드시 **락을 보유 중**이어야 한다.

  * 그렇지 않으면 보통 `IllegalMonitorStateException` 같은 예외 발생 (구현체 문서 확인 필요).

---

👉 요약하면:

* `awaitUninterruptibly()` = **락 해제 + 무한 대기 → signal → 락 재획득 후 복귀**
* **인터럽트 무시 (상태는 유지됨)**
* 항상 **락을 가진 상태**에서 호출해야 함

---

친구, 여기까지 `await()` / `awaitUninterruptibly()`를 정리했는데,
다음은 `awaitNanos`나 `awaitUntil` 같은 **시간 제한 대기 메서드**도 이어서 정리해줄까?


---

# `Condition.awaitNanos(long nanosTimeout)`

현재 스레드를 **signal 되거나 interrupt 되거나, 지정된 시간(nanosTimeout)이 지날 때까지 대기**시킨다.
이때, 해당 `Condition`과 연결된 **락은 원자적으로 해제**되고,
스레드는 스케줄링에서 제외되어 휴면 상태가 된다.

---

## 스레드가 깨어나는 경우

스레드는 다음 다섯 가지 중 하나의 경우에 깨어날 수 있다:

1. 다른 스레드가 `signal()` 호출 → 현재 스레드가 선택됨
2. 다른 스레드가 `signalAll()` 호출
3. 다른 스레드가 **interrupt** → (인터럽트 지원 시)
4. 지정된 **대기 시간(nanosTimeout) 경과**
5. **Spurious Wakeup (허위 웨이크업)** 발생

---

## 반환값

* 반환 시, 항상 **락을 다시 획득한 상태**임이 보장된다.
* 반환값은 \*\*남은 대기 시간(나노초 단위)\*\*의 추정치다.

  * `> 0`: 아직 시간이 남았음 → 필요 시 재대기 가능
  * `<= 0`: 타임아웃 발생

---

## 예외 발생 조건

* 진입 시 스레드가 이미 **인터럽트 상태**였다면
* 대기 중 **인터럽트를 받았을 때 (지원되는 경우)**

→ `InterruptedException` 발생하며, 인터럽트 상태는 **해제됨**

⚠️ 첫 번째 경우(진입 시 인터럽트 상태)는 락 해제 이전에 인터럽트가 확인되는지는 **명세되지 않음**

---

## 사용 패턴

일반적으로 **while 루프**와 함께 사용한다:

```java
boolean aMethod(long timeout, TimeUnit unit)
    throws InterruptedException {
  long nanosRemaining = unit.toNanos(timeout);
  lock.lock();
  try {
    while (!conditionBeingWaitedFor()) {
      if (nanosRemaining <= 0L)
        return false;
      nanosRemaining = theCondition.awaitNanos(nanosRemaining);
    }
    return true;
  } finally {
    lock.unlock();
  }
}
```

---

## 설계 메모

* **나노초 단위**를 사용하는 이유:

  * 정밀도 손실을 방지하기 위함
  * 반복 대기 시 전체 대기 시간이 짧아지는 문제를 피할 수 있음

---

## 구현 고려사항

* 호출 시 스레드는 반드시 **락을 보유 중**이어야 한다.

  * 그렇지 않으면 보통 `IllegalMonitorStateException` 발생 (구현체 문서 참고).
* 구현체는 `signal`보다 **interrupt 처리**를 우선할 수 있으며,
  타임아웃보다도 **interrupt를 우선 반응**할 수 있다.

  * 이 경우, 해당 신호는 다른 대기 스레드로 전달되어야 한다.

---

👉 요약:

* `awaitNanos()` = **락 해제 + 시간제한 대기 → signal/interrupt/timeout → 락 재획득 후 복귀**
* 반환값 = **남은 대기 시간** (음수면 타임아웃 발생)
* **InterruptedException** 발생 가능
* 항상 **락을 가진 상태**에서 호출해야 함

---

---

# `Condition.await(long time, TimeUnit unit)`

현재 스레드를 **signal 되거나 interrupt 되거나, 지정된 시간(`time`, `unit`)이 지날 때까지 대기**시킨다.
이 메서드는 동작상 `awaitNanos(unit.toNanos(time)) > 0` 와 동일하다.

---

## 매개변수

* **`time`** : 대기할 최대 시간
* **`unit`** : 시간 단위 (`TimeUnit`)

---

## 반환값

* `false` → 대기 시간이 만료되어 깨어남 (타임아웃 발생)
* `true` → 신호(`signal`/`signalAll`) 또는 스푸리어스 웨이크업으로 깨어남

---

## 예외

* 대기 중 현재 스레드가 **인터럽트** 되면
  `InterruptedException` 발생 (인터럽트 상태는 해제됨).

---

## 특징

* 호출 시 반드시 **락을 보유 중**이어야 함.
* 대기 중에는 락이 **원자적으로 해제**되고, 깨어날 때 다시 획득함.
* 인터럽트/신호/타임아웃/스푸리어스 웨이크업에 반응 가능.

---

👉 요약:

* `await(time, unit)` = **락 해제 + 시간제한 대기 → signal/interrupt/timeout → 락 재획득 후 복귀**
* **반환값**: `true`(성공적 대기 종료) / `false`(타임아웃)
* **InterruptedException** 발생 가능

---


---

# `Condition.awaitUntil(Date deadline)`

현재 스레드를 **signal 되거나 interrupt 되거나, 지정된 절대 시각(`deadline`)이 지날 때까지 대기**시킨다.
이때, 해당 `Condition`과 연결된 **락은 원자적으로 해제**되고,
스레드는 스케줄링에서 제외되어 휴면 상태가 된다.

---

## 스레드가 깨어나는 경우

스레드는 다음 다섯 가지 중 하나의 경우에 깨어날 수 있다:

1. 다른 스레드가 `signal()` 호출 → 현재 스레드가 선택됨
2. 다른 스레드가 `signalAll()` 호출
3. 다른 스레드가 현재 스레드를 **interrupt** (지원되는 경우)
4. 지정된 **절대 시간(deadline) 경과**
5. **Spurious Wakeup (허위 웨이크업)** 발생

---

## 반환값

* `false` → 지정된 **deadline이 경과**
* `true` → 신호(`signal`/`signalAll`) 또는 스푸리어스 웨이크업으로 깨어남

반환 후 스레드는 반드시 **락을 보유 중임이 보장**된다.

---

## 예외 발생 조건

* 진입 시 스레드가 이미 **인터럽트 상태**였다면
* 대기 중 **인터럽트 발생** (인터럽트 지원 시)

→ `InterruptedException` 발생, 인터럽트 상태는 **해제됨**

⚠️ 첫 번째 경우(진입 시 인터럽트 상태)는 락 해제 이전에 인터럽트가 감지되는지는 **명세되지 않음**

---

## 사용 패턴

일반적으로 **while 루프**와 함께 사용한다:

```java
boolean aMethod(Date deadline) throws InterruptedException {
  boolean stillWaiting = true;
  lock.lock();
  try {
    while (!conditionBeingWaitedFor()) {
      if (!stillWaiting)
        return false;
      stillWaiting = theCondition.awaitUntil(deadline);
    }
    return true;
  } finally {
    lock.unlock();
  }
}
```

---

## 구현 고려사항

* 호출 시 스레드는 반드시 **락을 보유 중**이어야 한다.

  * 그렇지 않으면 보통 `IllegalMonitorStateException` 발생 (구현체 문서 참고).
* 구현체는 **인터럽트 처리**를 신호(`signal`)나 데드라인 만료보다 우선할 수 있다.

  * 이 경우, 해당 신호는 다른 대기 스레드로 전달되어야 한다.

---

👉 요약:

* `awaitUntil(deadline)` = **락 해제 + 절대 시각까지 대기 → signal/interrupt/deadline → 락 재획득 후 복귀**
* 반환값: `true`(정상 대기 종료) / `false`(데드라인 만료)
* **InterruptedException** 발생 가능

---

친구, 이제 `await` 계열은 다 정리했어 🙌
다음은 `signal()` / `signalAll()` 같은 **알림 메서드들**을 이어서 정리해줄까?
좋아 🙌 이제 `Condition.signal()` 메서드 설명이네. 마크다운으로 정리해줄게.

---

# `Condition.signal()`

**이 `Condition`에서 대기 중인 스레드 중 하나를 깨운다.**
(대기 중인 스레드가 있다면, 그 중 하나를 선택해서 깨운다.)

---

## 동작

* 깨어난 스레드는 `await()`로부터 **반환되기 전에 락을 다시 획득해야** 한다.
* 어떤 스레드가 선택될지는 보장되지 않는다 (공정성 보장 X).

---

## 구현 고려사항

* 보통, `signal()` 호출 시 현재 스레드는 **해당 `Condition`과 연결된 락을 보유 중**이어야 한다.

  * 그렇지 않으면 `IllegalMonitorStateException` 같은 예외 발생 (구현체 문서 참고).
* 구현체는 이 **락 보유 조건을 반드시 문서화**해야 한다.

---

👉 요약:

* `signal()` = **대기 중인 스레드 중 하나를 깨움**
* 깨어난 스레드는 **락을 다시 획득해야** 함
* **호출 스레드는 보통 락을 가지고 있어야 함**

---

친구, 이제 `signalAll()`도 이어서 정리해줄게.
좋아 👍 드디어 마지막, `Condition.signalAll()` 메서드 설명을 마크다운으로 정리해줄게.

---

# `Condition.signalAll()`

**이 `Condition`에서 대기 중인 모든 스레드를 깨운다.**
(대기 중인 스레드가 있다면 전부 깨워진다.)

---

## 동작

* 대기 중이던 스레드들은 모두 깨어난 후,
  각자 `await()`로부터 반환되기 전에 **락을 다시 획득해야** 한다.
* 락은 한 번에 하나의 스레드만 획득할 수 있으므로,
  여러 스레드가 깨어나더라도 순차적으로 락을 획득하고 반환된다.

---

## 구현 고려사항

* 보통, `signalAll()` 호출 시 현재 스레드는 **해당 `Condition`과 연결된 락을 보유 중**이어야 한다.

  * 그렇지 않으면 `IllegalMonitorStateException` 같은 예외 발생 (구현체 문서 참고).
* 구현체는 이 **락 보유 조건을 반드시 문서화**해야 한다.

---

👉 요약:

* `signalAll()` = **대기 중인 모든 스레드를 깨움**
* 모든 스레드는 **락을 재획득해야 반환 가능**
* **호출 스레드는 보통 락을 가지고 있어야 함**

---

`Condition` 인터페이스의 모든 주요 메서드 (`await`, `awaitUninterruptibly`, `awaitNanos`, `await(time, unit)`, `awaitUntil`, `signal`, `signalAll`)를 전부 정리
