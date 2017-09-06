### 스터디 진행 - 이주원

## 공부 책
1. XML : XML 프로그래밍: 체계적으로 배우는 XML 원리와 응용, 한빛아카데미 (ISBN: 979-11-5664-181-0)
2. 안드로이드: Android Studio를 활용한 안드로이드 프로그래밍, 한빛아카데미 (ISBN: 979-11-5664-248-0)

## 2017-09-03
### XML: Chapter 02 - XML 문법 기초

![20170903-01](https://raw.githubusercontent.com/Mulgist/JaramStudy2017Fall_GitgubWiki_Images/master/Images/20170903-01.PNG)

[XML 파일 예시]


XML의 구조는 선언부, 데이터(+ 요소, 속성), 주석으로 되어 있다.

1. XML 선언부
XML 선언부는 아래와 같은 서식을 따른다. 선언부 선언 시 version 속성은 필수이며 encoding, standalone은 선택 표현이고 "<?xml"로 시작해야 하며 공백이 있어서는 안된다.

```{.xml}
<?xml version="버전" encoding="문자 코드" standalone="yes / no" ?>
```

2. XML 요소(Element) 및 속성(Attribute)
XML 요소는 XML 문서 내에 데이터를 표현하기 위한 태그 정의와 데이터를 말한다. XML 속성은 정보나 데이터를 표현하기 위한 방법이다.
요소를 만들 때 여는 태그가 있으면 닫는 태그도 있어야 하고 여는 태그는 <요소명>, 닫는 태그는 </요소명> 으로 자세한 것은 아래의 형식을 보자.

```{.xml}
<element1>데이터</element1>
<element2 attribute="속성값">데이터</element2>
<element3 attribute1="속성값" attribute2="속성값">데이터</element3>
```

![20170903-02](https://raw.githubusercontent.com/Mulgist/JaramStudy2017Fall_GitgubWiki_Images/master/Images/20170903-02.PNG)

[안드로이드의 레이아웃 xml 예시 (구조만 보자.)]


3. XML 주석(Comment)
XML 주석은 아래와 같은 형식을 따른다. XML 주석은 XML 선언보다 먼저 사용할 수 없으며 다른 요소의 내부에 사용할 수 없다. 또한 주석 내부에 '--' 무나를 사용할 수 없다.

```{.xml}
<!--Comment-->
```

## 2017-09-06
### XML: Chapter 02 - XML 네임스페이스
XML 네임스페이스(namespace)란 한 문서 내에 중복해서 정의하고 있는 요소나 이름이 충돌하는 것을 해결하고, 각각의 요소명이나 속성명을 정확하게 인식하게 하는 방법이다.

선언은 주로 접두사를 사용하여 선언하며, 이 경우 특정 요소에 대해 xmlns: (XML Name Space) 속성을 사용한다. 형식은 아래와 같다. 이 때, xmlns: 속성의 값은 어떠한 URI형식의 문자열이어야 한다. 주로 해당 요소나 속성에 대한 내용(혹은 XML 스키마)이 들어 있는 URL을 사용하지만 굳이 접속이 가능한 경로를 적지 않아도 된다. 즉, 가상의 URI로 작성할 수도 있다. (ex: http://www.aabbcd.org/xml)

```{.xml}
<prefix_name:element_name xmlns:prefix_name = "URI_Reference">
```

![20170906-01](https://raw.githubusercontent.com/Mulgist/JaramStudy2017Fall_GitgubWiki_Images/master/Images/20170906-01.PNG)

[XML 네임스페이스를 사용한 예시. 여기에선 "st"와 "pf"라는 이름의 네임스페이스를 선언하여 사용했다.]


### 안드로이드: Chapter 01 - 안드로이드 개발 환경 구축
JDK 8 & Android Studio

### 안드로이드: Chapter 02 - 안드로이드 애플리케이션 만들어보기

Chapter 02에 적혀 있는 내용대로 앱을 간단히 생성해보았다.

안드로이드앱 개발의 간단한 과정은 이렇다.

1. 안드로이드 프로젝트 생성
2. 화면 디자인 및 편집 (*.xml)
3. Java 코드 작성 및 수정 (*.java)
4. 프로젝트 실행 및 결과 확인 (실제 디바이스 or AVD)
5. 정상 작동되면 넘어가고, 아니면 2나 3과정으로 돌아가기 (무한반복...)
6. 안드로이드 애플리케이션 개발 완료

그리고 프로그래밍 도중, ActionBarActivity가 deprecation되어 AppCompactActivity로 수정하길 권유된 것에 대해서 궁금했는데, 안드로이드 스튜디오에서 제공하는 Support Library는 22.1.0 버전까지는 ActionBarActivity를 모든 액티비티의 Base 클래스로 정해줬지만 그 이후 버전부터는 모든 액티비티가 AppCompactActivity를 Base 클래스로 사용하기 때문이라고 한다.
