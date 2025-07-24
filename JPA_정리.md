
```java

repository.findById(person.getId())
          .orElseThrow(NoSuchElementException::new);

```

