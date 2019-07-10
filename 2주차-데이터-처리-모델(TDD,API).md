## 1. 개요
### 1.1 기본 요구사항은 다음과 같습니다.
1. ERD -> DB 구현 
2. Backend API 구현 
	->API 사양관리 -> Swagger -> API 목록(+사양)
	->TDD(테스트 주도 개발) -> 기능 구현
	1.비회원 시나리오
		-> 비회원으로 들어와서 결제까지
	2. 회원 시나리오
		-> 회원으로 들어와서 결제까지(회원가입->목록 이런식)

3. 결과물
	-> 물리 테이블이 있어야되고, 실제 구현 사용자 시나리오가 존재해야하고, 사용자 시나리오를 토대로 BackendAPI를 만들어놔야함
	-> 새로 저장소 파서 wiki에 링크달아놔서 readme로 테스트 사용법 써놔야한당.
	-> 사용자 시나리오 기준 기능 구현이 얼마나 됬는지 경과 적어놓고 
	-> get은 변화가없다 post는 하나라도 변화가 있따? get을쓰면 캐쉬를 쓸수있다?

    >Tip. TDD -> 테스트 주도 개발
	    ->로그인
		->로그인 Id, password
			-> 성공 case -> 아이디 비밀번호가 맞았을때
			-> 실패 case -> 1.비밀번호 틀렸을때 2. 빈값 3.입력형식  
      
	> validation library java
	-> javascript에서 validate 체크할 필요없다 backend에서 validate체크해도된다. 보안상 문제만 없게 한다면  

	[사용자스토리 관련 참고자료1](https://www.slideshare.net/JunyiSong1/scrum-on-user-story)  
	[사용자스토리 관련 참고자료2](http://neonebula.egloos.com/2200122)
### 1.2 1주차에서 변경사항
##### erd 다이어그램
##### 시퀀스 다이어그램
##### 암호화 변경사항

## 2. 프로젝트 바로가기  
[프로젝트 바로가기](https://github.com/2BSJ/cafe24-shoppingmall)