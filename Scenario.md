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

# 시간표
스마트폰 내에 저장된 시간표를 불러옵니다.