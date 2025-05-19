# 어노테이션 사용


> [!CAUTION]
> 어노테이션 인수로 `value`를 명시 하지 않으면 원격 호출 시 에러


```JAVA
ResponseEntity<String> fileStream( @RequestParam(value = "bucket")String bucket ,
                                   @RequestParam String fileName // value = " " 이와 같이 인수 명시
)

```

```JAVA
    @PostMapping(value = "/upload-directory", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<Object> uploadDirectory(
                    @RequestParam(value = "bucketName", required = true, defaultValue = "public") String bucketName, 
                    @RequestBody List<MultipartFile> files

    ){
              //....
}
```