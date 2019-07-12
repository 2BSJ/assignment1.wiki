# Cafe24 - Assignment 쇼핑몰 만들기🚘


#### 구현계획
---

**6\~7주에 걸쳐 프로토타입을 만든다.**  
* 1주 설계(사용자 시나리오,ERD)  
* 2주 가상 데이터 처리하는 모델 (주문을 등록하는 모델,)  
* 3주\~6주 기본 기능(Web service(완전 심플한 출력하는 기본적인 모델),frontend,api(backend))  
* 7주 Web ui 확장한 구성( 사용자 시나리오를 반영한 ui)  

**1주차 말씀하신 구현 참고사항**  
* 쇼핑몰에서 주문하면 수량이 한개일때 다른사람이 먼저 주문하면 뒤에 주문한사람은 주문이안됨  
* 테스트 자동화 코드를 넣어야됨
* 사용자 시나리오 만든것 처럼 테스트코드를 만들어야됨(사용자 시나리오를 제대로 작성해놓으면
  테스트코드를 작성할 때도 쉽게 작성할 수 있음.)  


**2주차 말씀하신 추가 구현 참고사항**
* 사용자 시나리오 만든것 처럼 테스트코드를 만들어야됨(사용자 시나리오를 제대로 작성해놓으면
  테스트코드를 작성할 때도 쉽게 작성할 수 있음.)
* 장바구니는 회원과 비회원을 나누지않음, 테이블을 회원과 비회원으로 나누어서 회원과 비회원을 장바구니 테이블에 관계를 맺고
   장바구니에서 결제버튼을 누르면 바로 주문테이블로 들어가고 주문에서 마지막으로 보안확인(?)
* sha512를 써야함 지금 256은 보안정책에 걸린다.
* 주문번호 상품번호는 따로 관리해야된다. 주문번호는 카페24에서는 2019070800001 이런식으로 처리하는데 중복되면 안되기때문에 중복을 피하려면 어떻게 해야할까? 고민필요
* 장바구니정보는 상품 풍목 수량 금액이 들어있다. 회원이든 비회원이든 담아놓으면 관리자옵션에따라서 기간을 정하는데 보통 10일 최대 30일정도 된다.
	(이유는 재구매를 유도하기 위해서, 
* 즉시구매,장바구니를 통해서
* 언제구매할수 있고, 언제 판매할수 있냐?

#### 참고사이트
---
[Rest API](https://gmlwjd9405.github.io/2018/09/21/rest-and-restful.html)  
[Junit을 이용한 단위테스트](https://epthffh.tistory.com/entry/Junit%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EB%8B%A8%EC%9C%84%ED%85%8C%EC%8A%A4%ED%8A%B8)  
[Junit MockMVC](https://wedul.site/131)  
[Junit spring 자세하게 설명 정독](https://ktko.tistory.com/entry/JUnit-Test?category=703665)  
[Junit spring 설명 2 ](https://effectivesquid.tistory.com/entry/Spring-test-%EC%99%80-Junit4%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%ED%85%8C%EC%8A%A4%ED%8A%B8)

#### 바로가기
---
1주차 - 사용자 시나리오, 데이터베이스 설계하기 [바로가기](https://github.com/2BSJ/Cafe24-assignment1/wiki/1%EC%A3%BC%EC%B0%A8-%EC%84%A4%EA%B3%84(%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4,ERD))  
2주차 - 데이터 처리모델(tdd,swagger)[바로가기](https://github.com/2BSJ/Cafe24-assignment1/wiki/2%EC%A3%BC%EC%B0%A8-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%B2%98%EB%A6%AC-%EB%AA%A8%EB%8D%B8(TDD,API))  
2주차 - [프로젝트 바로가기](https://github.com/2BSJ/cafe24-shoppingmall)


