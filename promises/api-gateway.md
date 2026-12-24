# 약속: API Gateway 주소 체계

2026-12-24 제정.

## 약속

개인 API는 서비스마다 서브도메인을 파지 않고, 하나의 주소 아래 경로로 모읍니다.

```
https://apis.allenlim.net/{service}/...
```

- `GET /` — 서비스 목록. 브라우저에는 HTML, `Accept: application/json`이면 JSON.
- `GET /health` — gateway 자체 상태.
- `ANY /{service}/...` — 해당 서비스로 전달되며, `/{service}` 접두사는 떼고 넘깁니다.
  서비스는 자기 경로(`/webhook`, `/health` 등)만 알면 됩니다.
- 서비스 이름은 kebab-case. 예약어(`health`, `_admin`, `docs`, `openapi.json`)는 쓰지 않습니다.
- 버전은 서비스 경로 안에서 표기합니다: `/{service}/v1/...` (필요한 서비스만).

## 구성: management gateway 1개 + 서비스 Worker 여러 개

- gateway Worker(`apis-router`) 하나가 `apis.allenlim.net/*`를 전부 받습니다.
- 서비스마다 독립된 Worker를 둡니다. 하나로 합치지 않습니다.
  - secret 격리: 각 Worker는 자기 secret만 봅니다.
  - 배포 격리: 한 서비스를 고치다 깨져도 다른 서비스는 계속 돕니다.
  - 오픈소스 서비스와 개인 서비스의 코드를 섞지 않습니다.

## 동적 등록 (dynamic registry)

- 서비스 등록 정보는 gateway 코드가 아니라 KV 레지스트리에 둡니다.
- **서비스 Worker를 재배포할 때 gateway를 재배포하지 않습니다.**
- 등록·수정·해제는 admin API로 합니다 (Bearer 토큰 필요).

```
PUT    /_admin/services/{name}   등록/수정
DELETE /_admin/services/{name}   해제
GET    /_admin/services          목록
```

- Worker 서비스는 gateway와 **다른 zone**의 내부 호스트명으로 연결합니다.
  예: `bridge-internal.atlkr.com`에 Workers route를 걸고, 레지스트리에 그 https 주소를 등록합니다.
  - 같은 계정의 workers.dev 주소로 Worker끼리 fetch하면 Cloudflare가 막습니다 (error 1042).
  - gateway와 같은 zone(allenlim.net)의 호스트명으로 fetch하면 Workers route를 타지 않고
    origin으로 가서 실패합니다 (실측 522).
  - 다른 zone의 호스트명은 정상적으로 route를 타므로, **새 서비스 추가도 gateway 배포 없이**
    레지스트리 등록만으로 됩니다.
- 외부 서비스도 같은 방식으로 https upstream URL로 등록합니다.

## gateway가 보장하는 것

- 전달 시 헤더를 붙입니다: `X-Api-Service`, `X-Forwarded-Host`, `X-Forwarded-Proto`,
  그리고 `X-Gateway-Secret`. 서비스는 이 헤더를 검사해 gateway를 거치지 않은
  직접 호출을 거부할 수 있습니다.
- 모르는 서비스는 404 JSON으로 답하고, 등록된 서비스 목록을 함께 줍니다.
- upstream에 닿지 못하면 502 JSON으로 답합니다.
- 오류 응답 형식은 하나로 통일합니다: `{ "ok": false, "error": "..." }`.

## 현재 등록된 서비스

| 경로 | 서비스 |
|---|---|
| `/notion-github/` | GitHub 이슈/PR를 Notion에 실시간 동기화 ([allenlabs/notion-github-bridge](https://github.com/allenlabs/notion-github-bridge)) |
