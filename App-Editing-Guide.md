# 앱 코드 다운로드받기
## 안드로이드 스튜디오를 처음 설치한 경우
1. 안드로이드 스튜디오를 켜서 Check out from version controll을 클릭합니다.  
![](https://github.com/TeamKapp/Docs/blob/master/pic/App_Editing_Guide/Screenshot%20from%202018-05-22%2017-11-14.png?raw=true)
2. Github를 클릭합니다.  
![](https://github.com/TeamKapp/Docs/blob/master/pic/App_Editing_Guide/Screenshot%20from%202018-05-22%2017-13-29.png?raw=true)
3. 자신의 Github ID와 비밀번호를 입력해서 로그인합니다.  
(스크린샷 없음)
4. Kapp 리포지토리에서 주소를 가져와서 붙여넣고 프로젝트를 다운로드받습니다.  
![](https://github.com/TeamKapp/Docs/blob/master/pic/App_Editing_Guide/Screenshot%20from%202018-05-22%2017-16-07.png?raw=true)
![](https://github.com/TeamKapp/Docs/blob/master/pic/App_Editing_Guide/Screenshot%20from%202018-05-22%2017-16-16.png?raw=true)
## 다른 프로젝트를 하다가 이 프로젝트를 다운로드받고 싶은 경우
- file->close project를 클릭합니다.  
그러면 위의 스크린샷과 동일한 창이 뜹니다.
## 저장된 프로젝트를 열고 싶은 경우
- file->open을 클릭합니다.

# 앱 구조
안드로이드 앱은 두 가지 부분으로 나누어져 있습니다. 바로 기능 실행 부분과 화면 표시(레이아웃) 부분인데, 각각 자바와 xml이라는 언어로 이루어져 있습니다.  
코드에 대한 글을 쓰기 앞서 프로그래머 분들이 Kapp 코드를 들여다본다면 한 눈에 보기에도 메소드 이름도 이상하고 객체도 이상하게 만들고 필요없는 함수도 만들고 주석도 괴랄한 점에 매우 놀랄 것이라고 장담합니다.  
## 자바
두 개의 패키지로 소스 파일들을 나누어 두었습니다. 두 개의 패키지는 각각 lib와 project.anonymous.kapp이라고 이름붙여져 있습니다.  
### lib
이 패키지에 들어있는 자바 코드들은 레이아웃을 전혀 건드리지 않습니다. 여기에 있는 클래스와 함수들은 프로그램의 여러 부분에서 가져다 쓰기 위해 만들어졌으며, 앱을 수정할 때 가져다 쓸 수 있는 코드들도 상당수 존재합니다.  
2018 리뉴얼 때 가져다 쓸 수 있는 클래스들은 다음과 같습니다.  
#### netload.java
인터넷 페이지를 그대로 다운로드받을 수 있습니다.  
사용법
```java
netload nload = new netload();
String a = nload.loadhtml("주소"); //html 전체를 받아옴
String b = nload.loadweb("주소", "태그");//특정 태그를 받아옴
Boolean c = nload.Checknetwork(context);//폰의 네트워크 상태를 체크함.
```
#### general.java
일반적으로 사용되는 코드들을 모아 두었습니다.  
```java
int i = general.yoon(5,2018);//2018년 5월이 몇일까지 있는지 알려줌.
```
#### FileIO
```java
FileIO fio = new FileIO();
fio.filepathcheck("경로");//파일을 저장할 폴더를 체크한다. 폴더가 없으면 자동으로 만들어준다.
fio.savefile("경로", "파일명", "파일내용");//전달된 경로에 전달된 파일이름으로 파일 내용을 넣은 파일을 만든다.
String a = fio.readfile("경로", "파일명");//전달된 경로와 파일이름에 에 일치하는 파일을 읽는다.
```
#### Meallib
동작하지 않습니다. 새로 만들거나 사용하지 말아야 합니다.
#### Noticelib
공지사항을 가져오기 위해 만들던 파일입니다.
역시 동작하지 않습니다.
#### wordlib
네이버 단어장 파싱 클래스입니다.  
netload와 함께 동작하는 것으로 보입니다.  
정상 동작합니다.  
### project.anonymous.kapp
일단 과제점 하고옴
## xml