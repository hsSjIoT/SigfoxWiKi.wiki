# 1. Project overview		
## 1-1. 고객사		
* 회사명 : [Tranter - IT](https://www.tranter-it.com/)
* 소재지 : [나이지리아](https://www.google.co.kr/maps/place/Tranter+IT+Infrastructure+Services+Limited/@6.5600894,3.361512,17z/data=!3m1!4b1!4m5!3m4!1s0x103b8d8c53d4a53f:0x36a10ef9b5cf5aef!8m2!3d6.5600841!4d3.3637007?hl=ko)
* 1990년 Tranter Group 설립		
* 2004년 Tranter IT 설립 (Tranter Group 의 IT Unit으로부터 분사)		
* 직원 300명 이상(엔지니어 250명 이상)		
		
## 1-2. 제품		
* Asset tracker - Gas cylinder tracker		
* Gas cylinder 의 Supply chain 관리 및 도난 방지		
		
## 1-3. FCST (2020-05-20)		
|__Project__|__FCST per year__|__FCST per project__|
|-------------|-----------------|--------------------|
|PJT1         |1M               |5M                  |
|PJT2         |1M               |1M                  |
|PJT3         |1M               |2M                  |
|__Total__    |__3M__           |__8M__              |	
		
## 1-4. 기술 요구사항		
### 1) 주요 요구사양 및 요청 가격 (2020-05-20)
|__#__|__Sigfox__|__BLE__|__WiFi__|__NFC__|__Accelerometer__|__GPS__|__요청 가격(usd)__|
|-----|-----|-----|-----|-----|-----|-----|-----|
|1|O|O||O|O||6||
|2|O|O|O|O|O||8||
|3|O|O|O|O|O|O|10||

※ 최초, (1) Sigfox + WiFi + Acc 또는 (2) Sigfox + BLE + Acc 이었음.

### 2) Sigfox RC		
* RC1 (아프리카 - 나이지리아)		
* 배터리 수명 : 5년		
  * Max. TX 2/day 및 움직임 감지시 동작 조건		
### 3) 기구 사양		
1.  형상, 사이즈 및 부착 방법 논의 중(TBD)		
2. ATEX 인증 획득 Class1 / Division2		
3. 방수방진 IP67	

![ATEX class 1,division2](https://github.com/hsSjIoT/SigfoxWiKi/blob/master/atex_class1_div2.PNG)	

4. 위치 정확도 10/100m in Cities, 100/500m in rural		
5. Temper proof		
		
## 1-6. 장착 대상 Asset (Gas cylinder)	
![Gas cylinder](https://github.com/hsSjIoT/SigfoxWiKi/blob/master/gasCylinder.PNG)