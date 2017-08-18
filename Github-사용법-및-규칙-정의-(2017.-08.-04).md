# github 시작
1. git 가입 (login name, pw기억)
2. git 설치 (Win: git bash terminal 설치필요.  OSX/Linux: terminal에서 `sudo apt install git`)
3. terminal에서 로컬드라이브 폴더를 하나 생성후 이동. (ex: `mkdir myProject`)
4. 이미지 복제 (이주소는 항상 해당 웹repository 메인페이지에 녹색버튼누르면 나옴)

   `git clone https://github.com/thkim107/sim.git`
5. git 디렉토리 선언: (해당 폴더로 이동후,)
   `git init`


# git으로부터 업데이트 및 수정된파일 업로드
1. 항상 먼저 `git pull` :코드를 최신상태로 업데이트한후 작업하는게 **중요!!**

  (... 코딩 완료후...)

2. `git add "내가 고친 파일이름"`
3. `git commit -m "코드 업데이트 내용에 관한 코멘트"`
4. `git push origin master`  >로그인명, 패스워드 입력후 업로드성공.


# github 일거리 분배 및 요청
1. 우리 프로젝트 [웹페이지](https://github.com/thkim107/sim)를 브라우저로 띄우고,
2. **issue**에 있는것들이 할일들. 
3. **일 만들기**: new issue > 작성 > 오른쪽에 Asignee(일할사람 선택), project, milestone해당사항 선택.
4. **일 참여하기**: 오픈된 issue 선택, asignee에 자신을 포함시킴. 일이 마무리되면 close issue.
5. **마일스톤 만들기**: issue에서 milestone선택후 우리의 경우 다음미팅까지 구현할 내용및 날짜를 정함.

 
# 하나의 코드로부터 여러명에의해 다양하게 파생된 코드가 생성될때
* branch(원본에서 파생된 자신만의 버전)를 만들어서 따로 작업후, pull request를 통해 관리자(태훈)에게 원본(master)에 반영해달라고 요청하는게 원칙적인 방법임. 
* 그렇지만 우리는 작은규모이므로 그냥 파일명 바꿔서 올리는게 편함 (예: rnn.py 로부터 각자 자신의 버전을 4개 만든경우 rnn_sungkyun.py)