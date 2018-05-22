# 메인
이 어플리케이션은 Fragment 방식으로 구현되었습니다.  
따라서 다음 항목인 [급식](#급식)이 메인 페이지 역할을 수행하며, 코드 상에서의 MainActivity는 각 Fragment들을 바꿔 주는 역할을 수행합니다.
> Fragment 방식이란?  
> Activity(화면)하나가 Fragment(창)을 여러 개 가지고서 서로 바꿔 주는 클래스  
> [참고](https://developer.android.com/guide/components/fragments?hl=ko)

각 Fragment(급식, 시간표, D-DAY, 추가 기능 화면, 여러 추가 기능 Fragment들)이 모두 Fragment를 상속한 클래스에서 관리합니다.  
각 Fragment간의 전환은 스와이프(가로로 넘기기)(4개의 주요 Fragment), 버튼(추가 기능 선택)을 사용합니다.

# 급식
나이스 페이지의 급식을 가져옵니다.  
급식 데이터는 주간 급식(알러지 정보 등 여러 가지 세부 정보를 받을 수 있음), 월간 급식(간단한 정보 위주로 나옴)을 받을 수 있으며,  
초기 버전에서 썼던 주간 급식 방식의 파싱도 코드 상에는 남아있습니다.  
하지만 나이스 홈페이지가 개편되면서 API가 변경되었으므로 새로운 급식 파싱 방법을 찾거나, 혹은 이걸 쓰면 됩니다.[급식 파싱 API(비공인)](https://github.com/agemor/school-api)  
![](https://lh3.googleusercontent.com/RcDFDK14O8oG3_oJhOOmxmVx42gnPY2yHC9PrBuUm4WBnd57LOjFIJD2AIyzs3XSEA=w1920-h987-rw)

# 시간표
스마트폰 내에 저장된 시간표를 불러옵니다.
Spinner라고 불리는 드랍 다운 리스트에서 학년 반을 선택하면 시간표의 내용을 바꿔서 각 학년에 맞는 시간표를 구현하였다고 합니다.
시간표는 DB 형태로 저장되며 자동 업데이트 기능은 없어서 개발자가 매 학기마다 업데이트시켜줘야 합니다.
![](https://lh3.googleusercontent.com/kz1B6sAaLaKS1GIql4M4krzZfClfq4ejshIqKV9ydKcLbqDDDYUWmNsVOU3fyZ1YU84=w1920-h987-rw)

# D-Day
수능 날짜로부터 몇 일, 중간고사/기말고사 날짜로부터 몇 일, 내가 설정한 날짜로부터 몇 일 남았는지 알려 줍니다.
이 기능 역시 개발자가 직접 수능 날짜, 중간고사/기말고사 날짜를 설정해 줘야 합니다.  
![](https://lh3.googleusercontent.com/LMOZxiNdyR3LXXvM_HZzg5e0bd-JxXzB9gXl-wpCMiT9tE6fFLKxmG2LsI-1b9r1ug=w1920-h987-rw)

# 더보기
추가 메뉴들을 표시합니다. 학사일정, 단어, 공지사항, 학교소개, 개발자 정보가 있으며 클릭하면 해당 프래그먼트로 이동합니다.  
![](https://lh3.googleusercontent.com/kbmopFCHp4itNog8Tt_wH0zkJ8z0qWud4wQqn7DntIP3XYwxBk8mbnL1oe1VWxF3SVud=w1920-h987-rw)

## 더보기-학사일정
레이아웃만 만들어져 있고 미구현 상태입니다.  
![](https://github.com/TeamKapp/Docs/blob/master/pic/Scenario/Screenshot%20from%202018-05-22%2016-51-45.png?raw=true)
## 더보기-단어
네이버 단어장에서 단어 5개를 불러와서 내용과 뜻을 띄워줍니다. 매일 단어가 바뀌므로 오늘의 영단어라고 메뉴 이름을 바꾸는 게 좋겠습니다.
여전히 코드를 안 바꿔도 쓸만한 기능들 중 하나입니다.
## 더보기-공지사항
서버를 구할 수 없어서 구현을 할 수 없었습니다...라고 뜹니다.
~~아냐! 넌 할수있어!~~
## 더보기-학교소개
[더보기-단어](#더보기-단어)로 이동합니다.
## 더보기-개발자 정보
앱 로고가 떴다가 점점 어두워지며 Team kapp이라는 글씨가 페이드 인 했던 것으로 기억납니다.