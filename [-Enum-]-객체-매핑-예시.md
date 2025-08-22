Boolean 필드 조합을 Enum 매핑 패턴

> [!note]
> 다수의 **Boolean 필드** (`f1`, `f2`, `f3` 등)를 객체의 값 조합을 **비트마스크**를 활용하여 열거형(Enum)으로 **객체 생성·매핑**

---

## 1. 문제 정의

- 여러 Boolean 필드를 가진 객체가 있을 때,  
  각 필드 조합별로 명확한 타입을 구분하고 싶다.
- 예를 들어,  
  - `Element(true, false, true)`  
  - `Element(true, true, true)`  
  - ... 등 다양한 조합에 따라 타입 분기를 쉽게 하고 싶다.
- 이 때,  
  - 모든 조합을 **Enum**으로 정의하고  
  - 객체의 필드 값으로 타입을 **자동 판별**하는 메서드를 제공한다.

---

## 2. 비트마스크 기반 Enum 자동 생성

### 2.1 비트마스크란?

- Boolean 값(`true`/`false`)을 1/0으로 간주하여  
  여러 개의 필드를 하나의 정수값(비트 조합)으로 변환하는 방법.
- 예시 (필드 3개: f1, f2, f3):
    - `true, false, true` → 101(2진수) → 5(10진수)
    - `false, true, false` → 010 → 2

---

### 2.2 Enum 선언 예시

```java
public enum ElementType {
    TYPE_0("000"), // false, false, false
    TYPE_1("001"), // false, false, true
    TYPE_2("010"), // false, true, false
    TYPE_3("011"), // false, true, true
    TYPE_4("100"), // true, false, false
    TYPE_5("101"), // true, false, true
    TYPE_6("110"), // true, true, false
    TYPE_7("111"); // true, true, true

    private final String bits;

    ElementType(String bits) { this.bits = bits; }

    public String getBits() { return bits; }

    /**
     * Boolean 배열(필드) 조합에 따라 Enum 반환
     * Ex) fromBooleans(true, false, true) => TYPE_5
     */
    public static ElementType fromBooleans(boolean... bools) {
        int value = 0;
        for (int i = 0; i < bools.length; i++) {
            if (bools[i]) value |= (1 << (bools.length - 1 - i));
        }
        return values()[value];
    }
}
```
- **TYPE_0 ~ TYPE_7** : 3개 필드의 모든 조합(2³=8개)  
- **bits 필드** : 각 타입의 비트 패턴을 문자열로 저장

---

### 2.3 비트마스크 매핑 메서드

- `fromBooleans(boolean... bools)`  
  - Boolean 필드 배열을 받아 비트마스크 연산으로 타입 판별
  - 필드 순서와 개수에 따라 유연하게 동작

---

## 3. 실제 객체와 Enum 타입 연동 예시

```java
public class Element {
    private final boolean f1, f2, f3;

    public Element(boolean f1, boolean f2, boolean f3) {
        this.f1 = f1;
        this.f2 = f2;
        this.f3 = f3;
    }

    public ElementType getType() {
        // Boolean 배열로 전달
        return ElementType.fromBooleans(f1, f2, f3);
    }
}
```
- 객체의 필드 값을 `ElementType` Enum으로 판별

---

## 4. 사용 예시 및 결과

```java
public class Main {
    public static void main(String[] args) {
        Element e1 = new Element(true, false, true);
        System.out.println(e1.getType()); // TYPE_5
        System.out.println(e1.getType().getBits()); // 101

        Element e2 = new Element(true, true, true);
        System.out.println(e2.getType()); // TYPE_7
        System.out.println(e2.getType().getBits()); // 111

        Element e3 = new Element(false, false, true);
        System.out.println(e3.getType()); // TYPE_1
        System.out.println(e3.getType().getBits()); // 001
    }
}
```
- 각 객체는 자신의 필드 값 조합에 따라 고유 타입을 반환

---

## 5. 확장 및 자동 생성기 활용

### 5.1 필드가 늘어날 때

- 필드가 4개면 2⁴ = 16개 조합
- Enum 선언부와 매핑 메서드는 자동 생성기로 쉽게 확장 가능

### 5.2 자동 생성 코드 예시

아래 코드는 필드 개수만 바꿔주면 모든 Enum 조합을 코드로 출력해줍니다.

```java
public class EnumGenerator {
    public static void main(String[] args) {
        int fields = 3; // 필드 개수
        System.out.println("public enum ElementType {");
        for (int i = 0; i < (1 << fields); i++) {
            String name = "TYPE_" + i;
            String bits = String.format("%" + fields + "s", Integer.toBinaryString(i)).replace(' ', '0');
            System.out.println("    " + name + "(\"" + bits + "\"),");
        }
        System.out.println("    ;\n");
        System.out.println("    private final String bits;");
        System.out.println("    ElementType(String bits) { this.bits = bits; }");
        System.out.println("    public String getBits() { return bits; }");
        System.out.println("    public static ElementType fromBooleans(boolean... bools) {");
        System.out.println("        int value = 0;");
        System.out.println("        for (int i = 0; i < bools.length; i++) {");
        System.out.println("            if (bools[i]) value |= (1 << (bools.length - 1 - i));");
        System.out.println("        }");
        System.out.println("        return values()[value];");
        System.out.println("    }");
        System.out.println("}");
    }
}
```

---

## 6. 장점 & 활용 포인트

- **가독성** : 각 조합을 명확한 Enum 타입으로 관리
- **확장성** : 필드 수가 늘어나도 패턴 유지 및 자동 생성 가능
- **유지보수성** : switch-case, 분기 처리, Enum 기반 관리가 쉬워짐
- **예외처리** : 미지의 조합은 Enum에 없는 타입으로 예외 처리 가능

---

## 7. 기타 (Map 방식, 비트마스크 활용 팁)

- 비트마스크 외에, 조합별로 특별한 로직이 필요할 경우  
  Map 기반 매핑(`Map<List<Boolean>, ElementType>`)도 활용 가능
- 필드가 32개까지는 int, 그 이상은 long/BigInteger로 비트마스크 확장

---

## 8. 참고 및 활용 예시
- 상태 관리,  
- 조합별 정책 분기,  
- UI/비즈니스 로직에서 타입 명확화 등...


[ElementType_enum_wiki_detailed_Version4.md](https://github.com/user-attachments/files/21931190/ElementType_enum_wiki_detailed_Version4.md)
