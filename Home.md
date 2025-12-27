PR 제목: 토큰 갱신 로직 및 백엔드 프록시 엔드포인트 구현
개요
이 PR은 프론트엔드에서의 주기적인 토큰 갱신 로직과 이를 지원하기 위한 백엔드 프록시 API를 구현합니다.

주요 변경 사항
프론트엔드 (Svelte)
API 추가: 
src/lib/apis/auths/index.ts
에 
refreshSession
 함수를 추가하여 /auths/refresh 엔드포인트를 호출하도록 구현했습니다.
레이아웃 업데이트: 
src/routes/+layout.svelte
에 갱신 로직을 추가했습니다.
주기적으로 localStorage의 특정 토큰(예: request_token)을 확인합니다.
유효한 토큰이 존재할 경우 
refreshSession
 API를 호출하여 세션을 갱신합니다.
갱신된 토큰으로 localStorage 및 사용자 스토어를 업데이트합니다.
백엔드 (Python/FastAPI)
환경 변수 추가: 
backend/open_webui/env.py
에 REFRESH_TOKEN_URL 환경 변수를 추가했습니다.
엔드포인트 추가: 
backend/open_webui/routers/auths.py
에 POST /auths/refresh 엔드포인트를 구현했습니다.
클라이언트로부터 받은 Authorization 헤더를 그대로 사용하여 REFRESH_TOKEN_URL로 정의된 외부 인증 서버로 요청을 프록시합니다.
설정 방법
백엔드 환경 변수(.env)에 다음 값을 설정해야 합니다:

REFRESH_TOKEN_URL="https://your-auth-provider.com/refresh"
테스트 방법
.env에 REFRESH_TOKEN_URL을 설정합니다.
프론트엔드에서 localStorage에 리프레시 토큰(키 이름: request_token 등)을 설정합니다.
설정된 주기(기본 5분)가 지나면 네트워크 탭에서 /auths/refresh 호출이 발생하는지 확인합니다.