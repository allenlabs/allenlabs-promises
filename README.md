# allenlabs-promises

Allen Labs가 스스로에게 한 "약속"들 — 설계 표준과 운영 원칙을 공개해 두는 저장소입니다.
코드가 아니라 약속을 기록합니다. 각 약속은 왜 정했는지, 무엇을 보장하는지, 예외는 무엇인지를 함께 적습니다.

## 약속 목록

| 약속 | 내용 |
|---|---|
| [API Gateway](promises/api-gateway.md) | `apis.allenlim.net` 주소 체계와 management gateway 운영 방식 |
| [공개 경계](promises/publication-boundary.md) | 재사용 변경은 public에서 먼저 검증·공개하고 private로 옮긴다 |
| [비밀 관리](promises/secrets.md) | 비밀값은 저장소·메모리·채팅에 넣지 않는다. 이름과 위치만 기록한다 |
| [데이터 소유권 분리](promises/data-ownership.md) | 연동 도구는 남의 소유 필드를 쓰거나 지우지 않는다 |
| [검증 후 완료 선언](promises/verification.md) | 배포 성공은 정확성이 아니다. 확인한 범위 안에서만 말한다 |
| [서버리스 우선](promises/serverless-first.md) | 새 서비스는 Workers + D1/KV/R2를 기본으로 검토한다 |
| [비용 상한과 자동 강등](promises/cost-guardrail.md) | 상한을 먼저 정하고, 넘으면 자동으로 줄이고 알린다 |

## 원칙

- 약속은 지킬 수 있는 것만 적습니다. 못 지키게 되면 약속을 지우지 않고, 바뀐 이유를 기록합니다.
- 비밀값(secret, 토큰, 비밀번호)은 이 저장소에 절대 넣지 않습니다. 이름과 위치만 적습니다.
- 개인 정보와 고객·환자 데이터는 넣지 않습니다.
