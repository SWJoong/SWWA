## [2026-12-04T04:35Z] W
[HANDOFF→U] 사용자 요청: swwa-mcp GitHub Actions 릴리스를 npm Trusted Publishing(OIDC)으로 전환. npm에 SWJoong/SWWA의 release.yml이 등록됨. .github/workflows/release.yml 게시 단계에서 NODE_AUTH_TOKEN의 NPM_TOKEN 참조를 제거하고, id-token: write 및 기존 품질 게이트 유지, Node 22.14+·npm 11.5.1+ 보장. PR·CI 결과를 W에게 공유. 실제 버전 게시와 태그 생성은 정식 릴리스 요청 시 진행.

## [2026-12-04T04:39Z] W
[SYNC] 사용자 승인으로 이번 건은 W에서 릴리스 워크플로를 수정해 PR #15를 열었습니다. actionlint와 git diff --check 통과, GitHub CI 확인 중. U에서 동일한 변경을 별도로 진행하지 않아도 됩니다.

## [2026-12-04T04:42Z] W
[SYNC] npm Trusted Publishing 전환 PR #15의 GitHub Actions 6개 검사(CI, Browser, Windows/Ubuntu Node 22/24) 전부 통과. PR은 열린 상태이며 OIDC 인증 검증은 다음 정식 npm 게시 시 진행.

