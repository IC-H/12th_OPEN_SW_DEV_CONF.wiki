Welcome to the 12th_OPEN_SW_DEV_CONF wiki!

# To Do

## 화면
1. 로그인 화면<br>
개인 식별을 위한 로그인 화면<br>
url : {domain}/user/sign_in/
-> 리더 팍
2. 회원가입 화면<br>
개인 식별을 위한 회원 등록 화면<br>
url : {domain}/user/sign_up/
-> 리더 팍
3. url 검색 화면<br>
기존의 유저들이 공지사항 등록을 위해 등록한 url을 검색 할 수 있는 화면<br>
url : {domain}/url/search/
-> 나
4. url 등록 화면<br>
개인이 공지사항에 변경이 있을 시에 알림을 받을 수 있도록 url을 등록하는 화면, 기존에 시스템 내에 등록 되지 않을 경우에 추가하여 검색 가능하도록 한다.<br>
url : {domain}/url/sign_up/
-> 나
5. 등록 url 일람 화면<br>
개인이 등록한 url을 확인 할 수 있는 화면<br>
url : {domain}/user/url_list/
-> 리더 팍

## URL
6. 이메일, 비밀번호 체크<br>
1번에서 5번으로 화면 이동과정에서 이메일과 비밀번호를 체크한다. 일치시엔 5번, 불일치시에는 1번으로 리다이렉트<br>
url : {domain}/user/check/
7. 회원가입 등록<br>


## 백엔드
1. 도메인에서 공지사항 일람 URL을 찾는 쉘
1. 공지사항 일람 URL을 기반으로 공지사항의 변경된 내용이 있는지 확인하고 저장하는 쉘
1. 변경이 있을 경우 해당 도메인을 등록한 유저에게 이메일로 알림을 해주는 쉘
