# Cloudflare Pages 배포 절차

이 문서는 설정 안내입니다. 에이전트가 Pages 프로젝트나 DNS를 직접 만들면 안 됩니다.

## 1. GitHub 저장소

이미 `sol2622/portfolio` 공개 저장소의 `main` 브랜치에 사이트가 있습니다. 출력 디렉터리는 저장소 루트입니다.

## 2. Pages 프로젝트 만들기

1. [Cloudflare Dashboard](https://dash.cloudflare.com)에 로그인합니다.
2. **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. GitHub 계정 `sol2622`의 `portfolio` 저장소를 연결합니다.
4. 빌드 설정:
   - Framework preset: **None**
   - Build command: 비움
   - Build output directory: `/` (루트)
5. **Save and Deploy**로 첫 배포를 기다립니다.
6. 발급되는 미리보기 주소는 보통 `https://portfolio.<계정>.pages.dev` 형태입니다. 실제 값은 대시보드를 따릅니다.

## 3. 커스텀 도메인

1. Pages 프로젝트의 **Custom domains**에서 `portfolio.hubcloud.cloud`를 추가합니다.
2. Cloudflare가 안내하는 DNS 레코드를 `hubcloud.cloud` 영역에 만듭니다. 대개는 다음과 같습니다.
   - 유형: **CNAME**
   - 이름: `portfolio`
   - 대상: 대시보드에 표시된 `*.pages.dev` 주소
   - 프록시(주황 구름): 켜 두는 것을 권장합니다.
3. SSL은 Cloudflare가 인증서를 발급할 때까지 기다립니다.

DNS와 커스텀 도메인은 사이트 소유자 확인 후에만 적용하세요.

## 4. 배포 확인

- https://portfolio.hubcloud.cloud
- https://portfolio.hubcloud.cloud/projects/xmas-party.html
- 없는 주소(예: `/no-such-page`)가 `404.html`로 보이는지
- 공유 미리보기(OG 이미지)가 보이는지

이후에는 `main`에 푸시하면 Pages가 다시 배포합니다.
