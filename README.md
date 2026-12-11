# StayHub

**팀 과제** · 프론트엔드와 백엔드를 분리한 호텔 서비스 팀 과제

## 프로젝트 소개

프론트엔드와 백엔드를 분리한 호텔 서비스 팀 과제입니다. 팀 단위로 진행한 프로젝트이며, 아래 기능은 팀 프로젝트 전체 범위입니다.

## 주요 기능

- 회원가입·로그인
- 호텔·객실 조회와 예약
- 예약 관리와 이용 후기

## 기술 스택

- React · Vite
- Node.js · Express · MongoDB

## 프로젝트 구성

- `stayhub-frontend/`: React 화면
- `stayhub-backend/`: Express API 서버
- `docs/`: 프로젝트 문서

## 실행 방법

각 폴더에서 패키지를 설치하고 실행합니다. 백엔드는 MongoDB와 환경변수 설정이 필요합니다.

```bash
cd stayhub-backend
npm ci
# .env.example을 .env로 복사하고 설정값을 채운 뒤
npm run dev
```

별도 터미널에서 프론트엔드를 실행합니다.

```bash
cd stayhub-frontend
npm ci
# .env.example을 .env로 복사하고 설정값을 채운 뒤
npm run dev
```

환경변수는 코드에서 사용하는 `process.env`·`import.meta.env` 항목을 확인하고 로컬 `.env`에 설정하세요.

## 저장소 안내

실제 `.env`, 인증서, 로컬 DB 백업, 의존성 설치 폴더와 대용량 모델·데이터는 포함하지 않습니다. 실행에 필요한 설정과 데이터는 각 실행 문서에 따라 별도로 준비하세요.
