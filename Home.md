# local dev 환경 설정

- `.env` 파일 생성  
`VITE_APP_API_KEY=서비스키`입력

# prod 환경 설정

- reverse proxy 설정 (nginx)  

```shell
    location /api/current/ {
        proxy_pass https://apis.data.go.kr/1360000/VilageFcstInfoService_2.0/getUltraSrtNcst?serviceKey=서비스키;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /api/short-term/ {
        proxy_pass https://apis.data.go.kr/1360000/VilageFcstInfoService_2.0/getUltraSrtFcst?serviceKey=서비스키;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /api/daily/ {
        proxy_pass https://apis.data.go.kr/1360000/VilageFcstInfoService_2.0/getVilageFcst?serviceKey=서비스키;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
```
# 새로고침 404 에러에 대해  

- 원인 : React Router를 사용하는 Single Page Application(SPA)에서는 클라이언트 측 라우팅을 사용합니다. 새로고침을 하면 브라우저가 서버에 해당 경로의 리소스를 요청하지만, 서버에는 그 경로에 해당하는 실제 파일이 없어 404 오류가 발생합니다.
- 해결 방법 : 모든 요청을 index.html로 리다이렉트하도록 해야 합니다. 이렇게 하면 React Router가 클라이언트 측에서 올바른 컴포넌트를 렌더링할 수 있습니다.
  
```shell
    location / {
        try_files $uri $uri/ /index.html;
    }
```