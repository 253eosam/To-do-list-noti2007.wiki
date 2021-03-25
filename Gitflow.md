# Branch
- Main : 출시용 브랜치 (live 환경)
- Develop : 개발용 브랜치 (dev 환경)
- feature : 기능 개발, 이슈 진행 브랜치
- hotfix : live용 버그 수정 브랜치
- release: 개발 완료된 상태를 유지하는 브랜치 (PR 담당) -> release가 live에 올라감

# Rule
브랜치는 사용 후 제거.
### develop
- develop 브랜치는 Backend, Frontend, DevOps 공용으로 사용.
- develop 브랜치 PR없이 푸시 바로 진행 가능.
### feature
- Master에서 분기점 생성
- feature, hotfix 브랜치 생성시 - `feature/todonoti-[frontend/backend/devops]-(issue number)` 로 생성
### release
- release 브랜치는 Backend, Frontend, DevOps 공용으로 사용.
- release 브랜치는 새로운 버전 출시때마다 생성 - `release/todonoti-v1.0.0`
- release 브랜치에 코드 적용은 항상 **PR을 필수**로 함. pr 등록시 review 담당자 배정 후 승인 1개 이상시 머지 가능.

