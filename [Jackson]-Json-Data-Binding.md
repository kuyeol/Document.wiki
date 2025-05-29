# Json Data Binding

## Jackson Library

- 레퍼런스 링크
  - https://github.com/FasterXML/jackson-databind
  - https://jenkov.com/tutorials/java-json/jackson-objectmapper.html

### 단일 객체

```json
{
  "name": "johnDoe",
  "age": 25
}

```

```java
class Pojo{
    String name;
    Integer age;
}
```

```java
import com.fasterxml.jackson.databind.ObjectMapper;

ObjectMapper mapper= new ObjectMapper();

Pojo pojo =mapper.readValue(  json,Pojo.class );

```

### 배열 객체 

> [!Caution]
> 객체 배열 `[]` 심볼 전달 안될 시 에러 

```json
{
  "secrets": [
    {
      "name": "PASSWORD",
      "type": "kv",
      "latest_version": 1,
      "created_at": "2025-05-16T12:58:44.506111Z",
      "created_by_id": "596c1772-fe33-444c-9420-d042f98a063d",
      "sync_status": {},
      "static_version": {
        "version": 1,
        "value": "quarkus",
        "created_at": "2025-05-16T12:58:44.506111Z",
        "created_by_id": "596c1772-fe33-444c-9420-d042f98a063d"
      }
    },
    {
      "name": "USERNAME",
      "type": "kv",
      "latest_version": 1,
      "created_at": "2025-05-16T12:58:59.028217Z",
      "created_by_id": "596c1772-fe33-444c-9420-d042f98a063d",
      "sync_status": {},
      "static_version": {
        "version": 1,
        "value": "quarkus",
        "created_at": "2025-05-16T12:58:59.028217Z",
        "created_by_id": "596c1772-fe33-444c-9420-d042f98a063d"
      }
    }
  ]
}
```

```java

//Record1
public record SecretModel(
        String name ,

        String type ,

        Integer latest_version ,

        String created_at ,

        String created_by_id ,

        Map<String, Object> sync_status ,

        StaticVersion static_version
) {

}

// Record2
record StaticVersion(
        int version ,

        String value ,

        String created_at ,

        String created_by_id
) {

}


```

```java

  JsonNode node = getJsonDataMethod(); //json 데이터 객체 생성

  String jsonRoot = node.get( "secrets" ).toString(); //배열 진입점 파싱 해당 포인트 하위 객체 할당
```  

- 리스트 사용
```java
 List<SecretModel> secretModel = mapper.readValue( jsonRoot , new TypeReference<List<SecretModel>>() {
  } ); // 리스트로 객체를 생성
```
 - 배열 사용
```java
  SecretModel[] secrets = mapper.readValue( jsonRoot , SecretModel[].class ); // 배열로 객체 생성
```  

  
