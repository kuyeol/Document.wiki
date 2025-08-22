
```java
int roomInBelly = 5;

void eatCheese(int bitesOfCheese) {
   while (bitesOfCheese > 0 && roomInBelly > 0) {
      bitesOfCheese--;
      roomInBelly--;
   }
   System.out.println(bitesOfCheese+" pieces of cheese left");
}
```

> [!note]
> `bitesOfCheese > 0` && `roomInBelly > 0`
> 두 조건 중 **하나라도** `boolean` 만족하면 종료
