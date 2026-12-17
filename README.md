# 가축 방역 소요량 계산기

Cloudflare Workers + D1 + 정적 에셋 기반 앱입니다.

## 실행

1. `npm install`
2. `npx wrangler d1 create cattle_planner` 후 반환된 ID를 `wrangler.jsonc`에 입력
3. `npx wrangler d1 execute cattle_planner --local --file=schema.sql`
4. `npx wrangler d1 execute cattle_planner --local --file=seed.sql`
5. `npm run dev`

배포 전 원격 D1에도 `schema.sql`, `seed.sql`을 순서대로 `--remote` 옵션으로 적용합니다. `ADMIN_SECRET`은 `npx wrangler secret put ADMIN_SECRET`으로 설정하고 관리자 비밀번호 변경 시 `ADMIN_PASSWORD`도 secret으로 설정합니다. MAFRA 수집은 `MAFRA_API_KEY` secret과 서비스 ID가 필요합니다.

초기 42개 시군의 사육 수치는 **예시 데이터**입니다. 실제 통계로 오인하지 마세요. 공공데이터포털의 [한우](https://www.data.go.kr/data/15147310/fileData.do)·[육우](https://www.data.go.kr/data/15147316/fileData.do) CSV를 관리자 화면에서 각각 업로드할 수 있습니다. CSV는 시도/시군, 호수 또는 농가수, 두수 열을 인식합니다. 좌표는 초기 시군에 한해 제공되며 신규 시군은 좌표 보강이 필요합니다.

살처분·접종·예산·전파 위험도는 운영 계획용 단순 추정식입니다. 실제 방역 지침, 백신 포장 단위와 현장 판단에 따라 조정해야 합니다.
