## ✍ 프로젝트 소개
### 1. About
이 프로젝트는 gractor 기업협업 프로젝트로, 회사에 없는 다양한 **재난 대응 시스템(DRMS)** 를 제안하기 위해 경쟁사 사이트를 분석하고 클론한 서비스입니다.  
그 중 감염병 관련 시스템을 구현하였고, 실시간 데이터를 토대로 차트를 제공합니다. 

### 2. 기술 스택 소개 
![Untitled](https://user-images.githubusercontent.com/37296369/111068232-4a24eb00-850b-11eb-9352-686d8fb00847.png)

## ✍ 팀원 소개 및 역할 분배
사내 기술 스택을 배우고, 팀원간에 논의를 통해 이슈를 해결하다보니 대부분 공통 작업으로 진행했습니다. 
### 😀 김선미 Full-Stack, 팀장
[github page](https://github.com/ddubbu)
1. **원격 서버 접속 및 환경 구축**  
public ip 터널링 및 포트 포워딩을 통해 domain `[nas.gractor.com](http://nas.gractor.com)` 으로 사내 서버에 접근
2. **NoSQL data modeling** 🌟  
RDBMS와 NoSQL의 차이를 이해하고 단순 렌더링 및 데이터 업데이트 빈도에 따라 db 설계
3. **지도 시각화** 🌟  
d3 라이브러리를 이용해 서울특별시 구단위 지도를 구현하고 click, zoom, hover 이벤트를 구현
4. **실시간 데이터 시각화**  
mqtt, websocket 을 이용해 실시간 데이터를 받고 line, bar 타입의 차트 그리고 지도 업데이트
5. **로그인 및 세션 관리**  
브라우저에서 GET 요청 시 쿠키에 저장된 세션을 토대로 로그인 상태를 갱신한다. 이를 통해 새로고침 및 같은 브라우저에서 로그인 상태 공유 이슈를 해결했다.

### 😀 이현규 Full-Stack
1. **ssh 원격 서버 접속 및 환경 구축**  
public ip 터널링 및 포트 포워딩을 통해 domain `[nas.gractor.com](http://nas.gractor.com)` 으로 사내 서버에 접근 
2. Use **NoSQL Database**  🌟  
RDBMS와 NoSQL의 차이를 이해. Data를 왜 NoSQL에 저장하여 쓰는지 경험으로 알 수 있었다.
ElasticSearch 의 Index별로 저장된 Data는 분류하기도 쉽고 꺼내와서 사용하기도 쉽다.
3. **지도 시각화** 🌟  
Kakao Map API를 이용해 대한민국 지도를 구현하고 ElasticSearch에서 위도,경도 Data를 가져와 
마커를 찍고 위치를 시각화하고 위치찾기,길찾기 등의 기능을 적용하여 사용자 편의성을 높힘.
마커에 click, zoom, hover 이벤트를 구현.
4. **실시간 데이터 시각화**  
MQTT - WEBSOCKET - NUXT 
MQTT와 WEBSOCKET 을 이용해 Nuxt에 데이터를 전송 line, bar 타입의 차트를 그렸습니다.
5. **로그인 및 세션 관리**  
브라우저에서 GET 요청 시 쿠키에 저장된 세션을 토대로 로그인 상태를 갱신한다. 이를 통해 새로고침 및 같은 브라우저에서 로그인 상태 공유 이슈를 해결했다.


## ✍ 기획
### I. 핵심 기능
#### 1-1. dashboard page
재난 대응 단계별 현황 및 보고 내역을 파악할 수 있다. 
![5_2_1_Read_board](https://user-images.githubusercontent.com/37296369/111068545-87d64380-850c-11eb-8c8c-09c4946e9df2.gif)
#### 1-2. chart_map page
mqtt, websocket을 통해 실시간 데이터를 받고, 차트 및 지도를 통해 시각화한다.
![6_2_map_zoom_tooltip_with_grid](https://user-images.githubusercontent.com/37296369/111068621-e26f9f80-850c-11eb-95a0-e47d5b8b7c7f.gif)


### II. Flow Chart
#### Main Page
![gractor-DRMS - Main Page](https://user-images.githubusercontent.com/37296369/111068658-092dd600-850d-11eb-9854-def437c68334.jpg)
#### Hurb Page
![gractor-DRMS - Hurb Page](https://user-images.githubusercontent.com/37296369/111068657-08953f80-850d-11eb-8718-0d39b19a7420.jpg)
#### Dashboard Page
![gractor-DRMS - Dashboard Page](https://user-images.githubusercontent.com/37296369/111068656-07fca900-850d-11eb-9308-096861452608.jpg)
#### Chart_Map Page
![gractor-DRMS - Chart_Map Page](https://user-images.githubusercontent.com/37296369/111068655-06cb7c00-850d-11eb-8b08-3844c1974c86.jpg)

### III. DB Schema
![image](https://user-images.githubusercontent.com/37296369/111068679-1fd42d00-850d-11eb-9544-19d9be6808d6.png)

### IV. API 문서
//여기


## ✍ Final App view
### I. Loading, Main page (feat. 사내 서버 원격 접속)
1. ssh 를 통해 사내 서버에 원격으로 접속 후 프로젝트를 실행한다.
2. public ip 터널링 및 포트 포워딩을 통해 domain `[nas.gractor.com](http://nas.gractor.com)` 으로 사내 서버에 접근가능.  
(회사측에서 접근 권한을 허가한 public ip 만 접속 가능하다.)
![1_loading_main_url](https://user-images.githubusercontent.com/37296369/111068791-907b4980-850d-11eb-8020-5a21620e4ef7.gif)

### II. Sign Up
사이드바에 로그인 및 회원가입 섹션을 구현하였다.
![2_signup](https://user-images.githubusercontent.com/37296369/111068917-04b5ed00-850e-11eb-8b9c-00e028007a16.gif)

![3_3_session_logout](https://user-images.githubusercontent.com/37296369/111069026-755d0980-850e-11eb-95b8-a007c316c98d.gif)
![3_2_session_islogin](https://user-images.githubusercontent.com/37296369/111069035-78f09080-850e-11eb-941c-9b245202dfb8.gif)
![3_1_login](https://user-images.githubusercontent.com/37296369/111069038-7aba5400-850e-11eb-933b-146844865836.gif)
### III. Sign In
1. 로그인 이후 관리 중인 dashboard 리스트 페이지로 이동한다.
2. 같은 브라우저 상에서 같은 세션을 공유하고 있으므로 로그인 상태가 유지된다.
처음 왼쪽 페이지에서 로그인이 만료되어 접근 권한이 없었으나, 오른쪽 페이지에서 로그인 후 세션이 저장되면서 동일 브라우저인 왼쪽 페이지에서 권한이 생겼다.

마찬가지로 한 쪽에서 로그아웃 시 동일 브라우저에서 세션이 파괴되면서 접근 권한이 사라진다.


### IV. Manual Page
1. 21가지의 재난 카테고리 중 `감염병` 케이스를 분석하였습니다.
- 재난 대응 프로세스 페이지
drop-down box를 최소화 및 최대화 하는 이벤트를 구현하였습니다.
- 일반사항 및 위기경보 페이지
단순 렌더링 되는 페이지이지만 타입별 (`text`, `table`) 컨텐츠 필드를 다르게 설계하여 반복문 처리로 일반화 하였습니다.
2. 재난 대응 프로세스를 기반으로 추후 dashboard page 가 구현됩니다.  
재난 대응 프로세스(왼쪽) 는 단순 렌더링 되는 데이터로, dashboard(오른쪽)은 이를 기반으로 데이터 수정 및 추가가 빈번합니다.   
이에, db 설계 시 테이블(elastic search에서는 index) 을 분리하였다.
![5_2_2_manual_dashboard_일대일](https://user-images.githubusercontent.com/37296369/111068970-3d55c680-850e-11eb-8f77-dd15e7277dee.gif)


## 회고록 및 시행착오
* 김선미 회고록
