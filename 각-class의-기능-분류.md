PC 리스트 Activity
* PC방 리스트 표시
* 리스트에 즐겨찾기 된 항목 표시 (중요도 X)
* 화면 위치 값
* 키워드 검색(화면)
   1) 시도, 시군구, 읍면 검색
   2) 위도, 경도 값으로 변환 메소드
* 내 주변(화면)
   1) GPS로 위치 확인
   2) 근방 2km 이내 PC방 리스트 정보 가져오기
* 즐겨찾기(화면)
   1) DB에 저장된 즐겨찾기 리스트 정보 가져오기

설정 Activity (첫 화면 값)
* 첫 화면 설정
* 버전정보
* 문의하기

지도 Activity(PC방 명, 위도, 경도)
* 현재 위치 표시
* PC방 위치 표시

상세정보 Activity(PC방 고유번호)
* 매장 사진
* 공지사항
* 매장 정보(주소, 전화)
* 전화하기
* PC 사양(CPU, VGA, RAM)
* 좌석 현황

좌석 Activity(PC방 고유번호)
* GUI형식의 좌표 표시(On/Off, 사용시간, 점검중, 예약중 표시)

DBHelper class
* 테이블 연동

ListItem class
* PC방 정보(PC방 사진, PC방 명, 주소, 좌석, 지도 위치)

ListAdapter class
* ListItem 배열 저장