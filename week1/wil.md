HTTP : 웹에서의 프로토콜 , 요청과 응답으로 작동
GET : 조회
POST : 추가,등록
PUT :교체,생성
PATCH:일부 수정
DELETE :삭제




상품기능

-상품 정보 등록
HTTP Method : POST
URL : /members
-상품 목록 조회
HTTP Method : GET
URL : /members
-개별 상품 정보 상세 조회
HTTP Method : GET
URL : /members/{memberld}
-상품 정보 수정
HTTP Method : PATCH
URL : /members/{memberld}
-상품 삭제
HTTP Method : DELETE
URL : /members/{memberld}

주문기능

-주문 정보 생성
HTTP Method : POST
URL : /members
-주문 목록 조회
HTTP Method : GET
URL : /members
-개별 주문 정보 상세 조회
HTTP Method : GET
URL : /members/{memberld}
-주문 취소
HTTP Method : DELETE
URL : /members/{memberld}







![alt text](<스크린샷 2025-09-30 122049.png>)