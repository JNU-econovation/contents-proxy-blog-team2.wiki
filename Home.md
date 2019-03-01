## About Convention
### 1. Issue Convention

- 제목 앞에 []를 사용해서 이슈의 성격을 표시한다.
- 라벨링을 붙이도록 한다. 
- feature라벨이 붙은 이슈는 따로 브랜치를 파서 코딩한다.
- 기능 구현에 대한 이슈는 담당자를 할당한다. asignee에 할당하면 됨.



### 2. Branch Convention

- feature : 새로운 기능 구현
- refactor: 리팩토링
- bugfix: 버그 수정



### 3. Commit Convention

- 포멧 : {prefix}: {변경 내용} (#{이슈번호})
  -  예시 : feat: Dropbox 컨텐츠 연동 (#130)
- prefix
  - 기능 추가 : feat:
  - 오류 수정 : fix:
  - 잡다한 일 : chore
  - 문서화 : doc:
  - 리팩토링 : refactor:



### 4. Code Convention

- 객체지향생활체조의 컨벤션을 바탕으로 한다.
- 스페이스 대신 탭(tab)을 사용한다.