# 박진우 포트폴리오

개인 개발 포트폴리오 정적 사이트입니다. 예정 주소는 [https://portfolio.hubcloud.cloud](https://portfolio.hubcloud.cloud)입니다.

빌드 도구 없이 HTML/CSS만 사용합니다. Cloudflare Pages에 이 저장소의 루트를 그대로 올리면 됩니다.

## 로컬에서 보기

```bash
python3 -m http.server 4173
```

브라우저에서 http://127.0.0.1:4173 을 엽니다.

## 구성

| 경로 | 설명 |
|------|------|
| `/` | 소개와 선택된 프로젝트 |
| `/projects/xmas-party.html` | 크리스마스 홈파티 초대장 |
| `/projects/calculators.html` | 쉬운 계산기 |
| `/projects/size-guide.html` | 사이즈 가이드 편집기 (추상 설명, 화면 없음) |
| `/projects/image-pipeline.html` | 대량 상품 이미지 처리 파이프라인 (추상 설명, 화면 없음) |
| `/projects/bg-remove.html` | 배경 제거 모듈 |
| `/404.html` | 없는 경로용 페이지 |

스크린샷은 공개 라이브 페이지만 담았습니다. 업무 도구 화면은 넣지 않았습니다.

## 배포

Cloudflare Pages 연결과 커스텀 도메인은 [DEPLOY.md](DEPLOY.md)를 참고하세요. DNS와 Pages 프로젝트 생성은 저장소 주인 확인 후에 진행합니다.

## 아직 비워 둔 항목

프로필 사진, 경력·소속·직무명, LinkedIn 등 다른 SNS는 확인된 내용이 없어 넣지 않았습니다. 이메일 주소는 공개 사이트 [쉬운 계산기 문의](https://hubcloud.cloud/contact)에 적힌 값을 사용했습니다.
