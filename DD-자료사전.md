Main Activity
* pcListAdatper : pc방 리스트아답터
* pcFavorite[] : PC방 즐겨찾기 리스트 (int)
* firstView : 첫 화면 위치 값(int)
* iView : 화면 위치 값 (int)
* position1 : 시도 값 (String)
* position2 : 시군구 값 (String)
* position3 : 읍면동 값 (String)
* position4 : 나머지 주소값 (String)
* GPS_X : gps 위도 값(float)
* GPS_Y : gps 경도 값(float)
* version : 버전 정보(String)

지도 Activity
* GPS_X : gps 위도 값(float)
* GPS_Y : gps 경도 값(float)
* PC_name : PC방 이름 (String)
* PC_X : PC방 위도 값(float)
* PC_Y : PC방 경도 값(float)

상세정보 Activity
* PC_id : PC방 고유번호 (int)
* PC_image : PC방 이미지 (안떠도됨)
* PC_info : PC방 공지사항 (String)
* PC_address : PC방 주소(시, 군, 구) (String)
* PC_tel : PC방 전화번호
* PC_cpu : PC방 cpu (String)
* PC_vga : PC방 vga (String)
* PC_ram : PC방 ram (String)
* PC_totalSeat : PC방 총 좌석 (int)
* PC_spaceSeat : PC방 남은 좌석 (int)

좌석 Activity
* PC_XY[][] : PC방 총 크기(int 안의 값들이 seat의 좌석 번호)
* seat_number : 좌석 번호 (int)
* seat_state : 좌석 On, Off, 점검중, 예약중 (int)
* seat_usetime : 좌석 사용시간 (int)

DBHelper class
* PC방 리스트
* PC방 좌석 리스트 등

ListItem class
* PC_id : PC방 고유번호 (int)
* PC_image : PC방 이미지 (안떠도됨)
* PC_info : PC방 공지사항 (String)
* PC_address : PC방 주소(시, 군, 구) (String)
* PC_tel : PC방 전화번호
* PC_cpu : PC방 cpu (String)
* PC_vga : PC방 vga (String)
* PC_ram : PC방 ram (String)
* PC_totalSeat : PC방 총 좌석 (int)
* PC_spaceSeat : PC방 남은 좌석 (int)
* PC_price : PC방 시간당 가격 (int)

ListAdapter class
* ListItem[] : 각 PC방들의 배열