## 1. 생성 기준 브랜치

* master

## 2. 브랜치 명명 규칙

1. {Issue id}_{기능명 또는 개발 내용}
2. 기능명은 명사로 시작하고 대문자 사용 금지
3. 한 눈에 어떤 기능인지 알 수 있도록 명사로 시작해 동사가 포함된 복합 문장으로 작성.
4. 브랜치명이 길어지면 _ (언더바) 로 보기좋게 구분
5. feature , hotfix , release 세가지 자주 생성되는 브랜치는 폴더에 그룹화

* ex) 
   * 기능 : 회원가입 기능 개발
   * Issue Id : #1
   * 개발 내용 : 회원가입 기능 개발
   * Folder : feature
   * 브랜치명 : #1_user_login_기능_개발
   * git branch feature/#1_user_login_기능_개발


