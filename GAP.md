## GAP 역할
 - Broadcaster
  - 전송만 하는 역할. 주기적으로 advertising packet을 보낸다. 
  - 연결 data packet이 아니라 advertising packet으로 데이터 보냄 -> 어떤 장치라도 받을 수 있도록
  - Link Layer advertiser 역할
  - ex)온도센서가 데이터 보내는 경우
 - Observer
  - 수신만 하는 역할. broadcaster가 보내는 advertising packet을 수신.
  - Link Layer scanner역할
  - ex) 온도센서가 보내는 데이터는 받는 타블릿
 - Central
  - Link Layer master. peer와 다양한 연결할 수 있는 역할. central role는 항상 연결시 시작하는 역할. 
  - computing파워가 필요해서 핸드폰이 이 역할을 담당한다. 
 - Peripheral
  - Link Layer slave. advertising packet을 이용해서 central이 자신을 찾도록 하는 역할












