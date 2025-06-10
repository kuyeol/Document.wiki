
# 도커 파일 생성

> [!note]
> - 컨테이너 사용에 필요한 패키지 구성 : 이미지 빌드 시 설치
> - 엔트리포인트에 별도 쉘스크립트 사용 : 컨테이너 실행 후 명령 전달
> - 스크립트는 이미지 빌드 시 구성 경로에서 복제
 

## 예시 Ubuntu , JDK/GRAALVM , Ubuntu , Maven , Minio_CLI

> [!Note]
> - `export` `IMG_NAME`=이미지명
> - `export` `VERSION`=버전
> - `docker` `build` `-t` $`IMG_NAME`:$VERSION `.`

- 컨테이너 실행에 동적으로 인수 전달
    - export HOST=호스트명
    - export SERVICE_NAME=배포 서비스명,버킷 경로 사용
    - export USERNAME=아이디,미나이오
    - export PASSWORD=비번,미나이오
    - export HCP_CLIENT_ID=아이디
    - export HCP_CLIENT_SECRET=비번
    - export HOST_PORT=외부노출포트명

```shell
docker run -it  -d \
--name $SEVICE_NAME  \
-p HOST_PORT:$HOST_PORT \
-e HOST=$HOST \
-e SERVICE_NAME=$SERVICE_NAME \
-e USERNAME=$USERNAME\
-e PASSWORD=$PASSWORD \
-e HCP_CLIENT_ID=$HCP_CLIENT_ID \
-e HCP_CLIENT_SECRET=$HCP_CLIENT_SECRET \
$IMG_NAME:$VERSION
```
```shell
```shell
#!/bin/bash
set -e

# MinIO 설정
echo "🛰   Setting MinIO alias..."
mc alias set minio http://$HOST:9002 $USERNAME $PASSWORD

echo "🔄  Syncing from MinIO..."
mc mirror minio/docker/$USERNAME/ /workspace || echo "⚠  Mirror failed, continuing..."

# 최신 JAR 파일 실행
echo "🔍  Searching for the latest JAR file..."

# Workspace 디렉토리 기준으로 JAR 파일 탐색 및 정렬
LATEST_JAR=$(find /workspace -type f -name "*.jar" | sort -V | tail -n 1)

if [ -z "$LATEST_JAR" ]; then
    echo "❌ No JAR file found in /workspace. Exiting."
    exit 1
fi

echo "✔  Found JAR file: $LATEST_JAR"
echo "🚀  Launching application..."
java -jar "$LATEST_JAR"

# 추가적으로 컨테이너에 전달된 명령 실행
echo "🔄  Executing passed-in command..."
exec "$@"

```
```

```dockerfile
FROM ubuntu:latest

# 2. 기본 툴 설치 및 업데이트
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    unzip \
    git \
    gcc \
    make \
    libz-dev \
    maven \
    && apt-get clean && rm -rf /var/lib/apt/lists/*


# 3. GraalVM 다운로드 및 설치
WORKDIR /opt
RUN curl -sSL https://github.com/graalvm/graalvm-ce-builds/releases/download/vm-22.3.1/graalvm-ce-java17-linux-amd64-22.3.1.tar.gz -o graalvm.tar.gz && \
    tar -xzf graalvm.tar.gz && \
    mv graalvm-ce-java17-22.3.1 graalvm && \
    rm graalvm.tar.gz
    
# 4. GraalVM 환경 변수 설정
ENV JAVA_HOME=/opt/graalvm
ENV PATH=$JAVA_HOME/bin:$PATH

# 5. MinIO 클라이언트 설치
RUN mkdir -p /root/minio-binaries && \
    curl -sSL https://dl.min.io/client/mc/release/linux-amd64/mc \
    -o /root/minio-binaries/mc && \
    chmod +x /root/minio-binaries/mc
    
ENV PATH="/root/minio-binaries:$PATH"

# 5. 작업 디렉토리
WORKDIR /workspace

# 6. 환경변수 (런타임용)
ENV HOST=182.218.135.247
ENV USERNAME=redis
ENV PASSWORD=redisredis

# 7. 엔트리포인트 스크립트 복사
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

# 8. 포트 노출
EXPOSE 8080

# 9. 실행 커맨드
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["bash"]

```


> [!NOTE]
> 조합 : 
> > 
> ```bash
> docker run -d --rm --name my-deploy-server -p 8080:80 -v $(pwd):/app  -e ENVIRONMENT=production deploy-server:1.1.2 
> ```

- `-d` : 백그라운드에서 실행.
- `--rm` : 컨테이너 종료 시 삭제.
- `--name` my-deploy-server: 컨테이너 이름 지정.
- `-p` 8080:80: 호스트의 8080 포트를 컨테이너의 80번 포트에 연결.
- `-v` $(pwd):/app: 현재 디렉토리를 컨테이너의 /app 경로로 공유.
- `-e` ENVIRONMENT=production: 환경 변수 설정
      