> [!NOTE]
> CA (Certificate Authority)
> - 인증서를 발급해주는 기관


# Nginx 사용

- nginx 설치 후

- 인증서 설치
`sudo apt install certbot python3-certbot-nginx`

- 인증서 도메인 설정
`sudo certbot --nginx -d ung.ddns.net`

> [!tip]
> 해당 구성만 완료 시
> 사용 중인 포트가 https일 떄 `도메인주소:포트` 로 접속 가능
> - 키클록 구성은 자동으로 적용된 도메인으로 변경됨

## Nginx 설정 디렉토리
> `/etc/nginx/sites-available/`

### Nginx 서버 재시작:
` sudo systemctl restart nginx `