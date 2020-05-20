# 1. Project overview		
## 1-1. 고객사		
* 회사명 : Tranter - IT	
* 소재지 : 나이지리아	
* 1990년 Tranter Group 설립		
* 2004년 Tranter IT 설립 (Tranter Group 의 IT Unit으로부터 분사)		
* 직원 300명 이상(엔지니어 250명 이상)		
		
## 1-2. 제품		
* Asset tracker - Gas cylinder tracker		
* Gas cylinder 의 Supply chain 관리 및 도난 방지		
		
## 1-3. FCST		
| __ Project__|__FCST per year__|__FCST per project__|
|-------------|-----------------|--------------------|
|PJT1         |1M               |5M                  |
|PJT2         |1M               |1M                  |
|PJT3         |1M               |2M                  |
|__Total__    |__3M__           |__8M__              |	
		
## 1-4. 기술 요구사항		
  1) Connectivities : Wi-Fi 또는 BLE를 이용한 위치 정보 획득(Non-GPS)		
    (1) Sigfox + Wi-Fi		. 
    (2) Sigfox + BLE		
    → BLE를 이용할 경우, 사용자 스마트폰을 이용해야 한다는 제약 조건이 있음		
    → Wi-Fi, BLE 적용 디바이스의 공급가 및 IET10 POC 참조하여 결정 예정	

#	Sigfox	BLE	WiFi	NFC	Accelerometer	GPS	"요청 가격
(usd)"
1	O	O		O	O		6
2	O	O	O	O	O		8
3	O	O	O	O	O	O	10
	
  2) Sigfox RC		
    . RC1 (아프리카 - 나이지리아)		
    . 배터리 수명 : 5년		
    → Max. TX 2/day 및 움직임 감지시 동작 조건		
  3) 기구 사양		
    (1) 형상, 사이즈 및 부착 방법 논의 중(TBD)		
    (2) ATEX 인증 획득 Class1 / Division2		
    (3) 방수방진 IP67		
    (4) 위치 정확도 10/100m in Cities, 100/500m in rural		
    (5) Temper proof		
		
## 1-5. 요청 가격		
  * $10 이하 (협의 필요)		
		
## 1-6. 장착 대상 Asset (Gas cylinder)	