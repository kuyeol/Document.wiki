# 설치

```BASH
curl https://dl.min.io/client/mc/release/linux-amd64/mc \
  --create-dirs \
  -o $HOME/minio-binaries/mc
```

```bash
chmod +x $HOME/minio-binaries/mc
export PATH=$PATH:$HOME/minio-binaries/
```

# 버킷 연결

```bash
# 최신버전
mc alias set minio http://$호스트:9000 $유저명 $비번
```
```bash
# 구버전
mc config host add minio http://$호스트:9000 $유저명 $비번
```

```bash
# 구버전
mc config host add minio http://호스트:포트 {유저명} {비번}
```


# 사용 방법


> [!tip]
> 커맨드 마다 옵션 --[args] 사용해 덮어쓰기 삭제 등.. 

### Pull `mirror` 버킷 -> 로컬
```
mc mirror minio/docker/user1/ /my/jdk
```

### Push `cp`로컬 -> 버킷 
```
mc cp --recursive /my/jdk minio/docker/user1
```













