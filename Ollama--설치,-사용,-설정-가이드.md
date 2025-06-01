# GPU 활성화 안될 시

> [!Caution]
> - 리마 상태 확인 시 : $ `ollama ps` 
>   - 출력 :  gpu/100%
> - 실제 상태 : $ `watch -n 1 nvidia-smi` 1초간격 업데이트 
>   - 출력 : 0%

- 라마 로그 확인
```shell
journalctl -e -u ollama
```

## 1. 업데이트 재설치 / ✅ 해결
- 설치 스크립트와 동일
  - curl -fsSL https://ollama.com/install.sh | sh

## 2. 공식 문서 참고
- https://github.com/ollama/ollama/blob/main/docs/gpu.md