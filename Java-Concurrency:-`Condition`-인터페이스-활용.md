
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
