# nautymac.github.io

`https://nautymac.github.io/` 로 서비스되는 개인 GitHub Pages 사이트.
주 용도: **Tesla TMAP Companion** 안드로이드 앱([tesla-tmap-companion](https://github.com/nautymac))의
Tesla Fleet API 등록에 필요한 파일 호스팅.

## 구조

| 경로 | 용도 |
|---|---|
| `/.well-known/appspecific/com.tesla.3p.public-key.pem` | Tesla 차량 명령 서명 검증용 EC(prime256v1) 공개키 |
| `/.well-known/assetlinks.json` | Android App Links — OAuth 리디렉션(`/tesla/callback`)을 앱이 가로채도록 |
| `/tesla/callback` | OAuth Authorization Code 리디렉션 대상 (웹 폴백 페이지) |
| `/privacy.html` | 개인정보 처리방침 (Tesla 앱 등록 시 요구) |
| `.nojekyll` | Jekyll 비활성화 — `.well-known` 디렉터리가 그대로 서빙되도록 |

## Tesla 개발자 포털 설정값

- **Allowed origin URL**: `https://nautymac.github.io`
- **Allowed redirect URI**: `https://nautymac.github.io/tesla/callback`
- **OAuth grant type**: Authorization Code and Client Credentials

## 키 관리

- 공개키는 이 repo의 `.well-known/appspecific/com.tesla.3p.public-key.pem` 에 있음.
- **개인키**(`tesla-fleet-private-key.pem`)는 `tesla-tmap-companion/secrets/` 에만 있고 git에 올리지 않음.
  M6에서 tesla-http-proxy 서명에 사용.
- 재발급 시: `openssl ecparam -name prime256v1 -genkey -noout -out private.pem`
  → `openssl ec -in private.pem -pubout -out public.pem` 후 공개키 교체.

## 파트너 계정 등록 (앱 생성 후 1회)

```
POST https://fleet-api.prd.<region>.vn.cloud.tesla.com/api/1/partner_accounts
Authorization: Bearer <partner_token>
{ "domain": "nautymac.github.io" }
```

## assetlinks.json 지문

현재는 **디버그 서명 키**의 SHA-256만 등록되어 있음
(`F4:FE:43:...:6C`). 릴리스 서명 키를 만들면 그 지문을 배열에 추가할 것.
