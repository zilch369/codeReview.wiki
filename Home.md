Welcome to the codeReview wiki!

## discord 초대 url
- discord.gg/eAJhgjHq

## intelliJ commnu
- https://www.jetbrains.com/idea/download/?section=windows

## 클린코드 자료
 - https://drive.google.com/file/d/18au12jtyBv7R0ckRJAiKAQhTWZEnbIs3/view?pli=1



## 클린코드
- 유지보수성
- 'SW 공학' 목적 : 품질 유지 **SW 비용** 감소
- 버그 감소, 기능추가 빠름 --> 비용 감소
- 기업에서 클코 강제화 > 1.github 2.pr approve req 3.approve cond = 클코 > 문화 생성 업무 편함
- 애자일 
- **마인드 **- **저자**/**보이스카우트**

## 패러다임
- 절차지향
- **객체지향**
- 함수형프로그래밍: 선언형, ....

## **클코 정의**
**- 가독성**
**- 유지보수성(객체지향 전부 수용)**
**- 안전성(계약에 의한 코딩, 안전한 문법 사용)**


# 클코
- day1 : 정의 - 가독성(naiming/추상화), 안전성(계약 프로그래밍), 유지보수
- day2 : 유지보수(객체지향/예측성/KATA)

## day1
- 추상화 
- layer 

## unit test
- 개발팀 : unit test - regression test, 통합테스트
  class 단위로 테스트, 메서드 단위로 테스트
- 품질팀 : balck box...
- UT왕 xUnit --> JUnit + assertJ + Mockito
**- FIRST**

## TC
- 샘플코드 역할
- 유지보수 필요
- 한 tc는 한 tc만

##  계약에 의한 프로그래밍 : UT보다 실효성
**- preCondition**
**- postcondition**
**- 불변성**

## OOP
 message: 객체(모듈)간 통신
- 추상화
- 모듈화
- 의존도(결합도) 
- 응집도
- 일반화 generalization: 중복제거 <> 확장
- 다형성
- 캡슐화
- 예측성

## 추상화
**- 절차지향: 메서드, level**
**- 객체지향: interface, 정보 숨기기**
**- 함수형 프로그래밍: 구체적 알고리즘 숨기기**

## side effect

## 관게 6가지
- dependancy
- association
- aggregation
- composition
- generalization
- realization

- is-a
- has-a
- use-a

# 학습내용 정리
[Day1]
- 클린코드 정의,
- 가독성 / 유지보수성 / 안전성,
- 객체지향패러다임, 절차지향패러다임, 함수형프로그래밍 패러다임,
- "네이밍 / 메서드 추상화" 실습,
- 보이스카웃트의 룰 : 기존보다만 나은 것으로 바꿔주시면 되고, 반복,
- 저자 마인드 : 소스코드 책을 저자와 같다. 한번쓰고 끝 아닌, 반복적인 회고,
- 계약에 의한 프로그래밍
- precondition,불변성 유지,posecondition,
- Unit Test 사용법, FIRST,
- 실무 UnitTest 버그 검출률 < 계약의 의한 프로그래밍,

[Day2]
- 객체지향 패러다임,
각 모듈이 다른 모듈과 관계를 갖으면서, 각 모듈은 한가지 책임, 응집도 높아야해요 (당연)
각 모듈간에 의존강도... Coupling Loose 할수록 유지보수성 좋아요. 변경에 영향 덜끼침
각 모듈이 본인의 책임을 하면서 메세지 주고받거니하면서 하나의 시스템을 이루는 것,
- Java Class 구현 
필드, 메서드, 캡슐화, 추상화, Interface, 모듈간 관계,
- Side Effect / 예측성 높은 코드 TIP

# OOP
## SOLID
- OCP vs DIP
- 마틴 DIP : 
    1. 구체적인 클래스 참조 X
    2. 상속 X
    3. 

## vedio rental
- 

## smell
- 복잡성 : long method, large class, 추측일반화
- 구성 : data 뭉치, 긴 파라미터, 원시타입
- 응집도 SIP : 변경집중, 산탄수술
- 관계의존성 : 체이닝, 중개자

## 디자인패턴 - 뼈대
- 자주사용되는설계를일반화하여, 패턴으로정립한것
- 의사소통 vs 팀원학습
- 3개그룹 : 생성, 구조, 동작
- factory method
- builder (effective java) 체이닝
- singleton : log출력
- command
- 전략

## 29day
- DIP
- video rental
- code smell
- desing pattern

## 30day
- kata
- method refactoring
- class level refactoring