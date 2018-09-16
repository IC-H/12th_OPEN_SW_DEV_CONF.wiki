Welcome to the 12th_OPEN_SW_DEV_CONF wiki!

# To Do

## [화면](https://github.com/IC-H/12th_OPEN_SW_DEV_CONF/issues/15)
1. [로그인 화면](https://github.com/IC-H/12th_OPEN_SW_DEV_CONF/issues/16)<br>
개인 식별을 위한 로그인 화면<br>
url : {domain}/user/sign_in/
-> 리더 팍
2. [회원가입 화면](https://github.com/IC-H/12th_OPEN_SW_DEV_CONF/issues/17)<br>
개인 식별을 위한 회원 등록 화면<br>
url : {domain}/user/sign_up/
-> 리더 팍
3. [url 검색 화면](https://github.com/IC-H/12th_OPEN_SW_DEV_CONF/issues/18)<br>
기존의 유저들이 공지사항 등록을 위해 등록한 url을 검색 할 수 있는 화면<br>
url : {domain}/notice_url/search/
-> 충진
4. [url 등록 화면](https://github.com/IC-H/12th_OPEN_SW_DEV_CONF/issues/19)<br>
개인이 공지사항에 변경이 있을 시에 알림을 받을 수 있도록 url을 등록하는 화면, 기존에 시스템 내에 등록 되지 않을 경우에 추가하여 검색 가능하도록 한다.<br>
url : {domain}/user/url/register/
-> 충진
5. [등록 url 일람 화면](https://github.com/IC-H/12th_OPEN_SW_DEV_CONF/issues/20)<br>
개인이 등록한 url을 확인 할 수 있는 화면<br>
url : {domain}/user/url/list/
-> 충진(?)

## API
1. [이메일, 비밀번호 체크](https://github.com/IC-H/12th_OPEN_SW_DEV_CONF/issues/22)<br>
1번 화면에서 5번 화면으로 이동과정에서 이메일과 비밀번호를 체크한다. 일치시엔 5번 화면, 불일치시에는 1번 화면으로 redirect!<br>
url : {domain}/api/user/check/
-> 민재
2. [회원가입 등록](https://github.com/IC-H/12th_OPEN_SW_DEV_CONF/issues/23)<br>
회원가입시 정보 확인 및 등록. 데이터가 유효하지 않을시 2번 화면으로, 등록 후 1번 화면으로 redirect<br>
url : {domain}/api/user/register/
-> 민재
3. [url 등록](https://github.com/IC-H/12th_OPEN_SW_DEV_CONF/issues/24)<br>
4번 화면에서 유저가 선택한 url 등록한다.<br>
url : {domain}/api/user/url/register/
-> 충진

## [쉘](https://github.com/IC-H/12th_OPEN_SW_DEV_CONF/issues/25)
1. [도메인에서 공지사항 일람 URL을 찾는 쉘](https://github.com/IC-H/12th_OPEN_SW_DEV_CONF/issues/26)
1. [공지사항 일람 URL을 기반으로 공지사항의 변경된 내용이 있는지 확인하고 저장하는 쉘](https://github.com/IC-H/12th_OPEN_SW_DEV_CONF/issues/27)
1. [변경이 있을 경우 해당 도메인을 등록한 유저에게 이메일로 알림을 해주는 쉘](https://github.com/IC-H/12th_OPEN_SW_DEV_CONF/issues/28)
