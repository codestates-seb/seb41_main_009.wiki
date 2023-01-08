## Branch convention

- `dev`브랜치에서 아래와 같은 형식으로 브랜치를 생성한다.

  > `{feat}/{domain}`
  > 
  > domain: 구현하고자 하는 기능이 속한 영역 (ex. member, showcase, series...)
 
## Commit convention

- `{type} - #{issue-number} : {description}`

  > ex: `feat - #1 : 로그인 페이지 구현`

- type

  | type | description | 
  | -- | -- |
  | feat | 새로운 기능을 추가할 경우 |
  | fix | 버그를 고친 경우 |
  | style | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우 |
  | refactor | 프로덕션 코드 리팩토링 |
  | comment | 필요한 주석 추가 및 변경 |
  | docs | 문서를 수정한 경우 |
  | test | 테스트 추가, 테스트 리팩토링 (프로덕션 코드 변경 X) |
  | chore | 빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X) |
  | rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우 |
  | remove | 파일을 삭제하는 작업만 수행한 경우 |
