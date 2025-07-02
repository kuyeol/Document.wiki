Welcome to the Document wiki!



```java
public void compareDayOfWeek(DayOfWeek dayOfWeek){
    int comparison = dayOfWeek.compareTo(DayOfWeek.WEDNESDAY);
    if (comparison < 0) {
        System.out.println("It's before the middle of the work week.");
    } else if (comparison > 0){
        System.out.println("It's after the middle of the work week.");
    } else {
        System.out.println("It's the middle of the work week.");
    }
}
```

> ![table_20250702_204119](https://github.com/user-attachments/assets/3277cc39-32d2-41ef-a4ce-656c08b42207)
