1. [db_control.php](https://github.com/wearewolves/werewolf/blob/master/bbs/skin/werewolf/db_control.php)에 쿼리문을 작성한다.
2. Merge 후 Release로 실사이트에 적용한다.
3. http://werewolf.co.kr/bbs/skin/werewolf/db_control.php
로 접속해서 데이터베이스를 변경한다.
페이지 로딩 후 5초 안에 따로 에러 메세지("~ 실패")가 뜨지 않고 흰 화면만 보인다면 정상 적용된 것입니다.
4. ### 새로고침 엄금. 절대 하면 안 됩니다. db_control.php 페이지 접속은 딱 한 번만 합니다!
5. db_control.php 파일의 내용을 모두 삭제 후 다시 Merge -> Release를 거쳐 사이트에 재적용합니다.
6. **혹시 모를 페이지 접근으로 인한 의도치 않은 DB 변경을 방지하기 위해 (저장소에서 db_control.php 파일을 제거하고 Release를 해도 실제 서버에서는 db_control.php 파일 자체가 삭제되지 않기에) 내용을 비우고 재적용합니다.**
7. DB는 큰 공사를 할 게 아니라면 건드릴 일이 없습니다. 주의해서 사용해주세요.