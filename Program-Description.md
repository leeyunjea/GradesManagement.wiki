# 프로그램 설명

이 프로그램은 나의 학사를 관리하는 프로그램으로 controller dao filter model service view 총 5가지로 나눠진다. 

1. 내가 수강했던 과목의 년도, 학기별로 이수과목을 볼 수 있다. 상세보기를 클릭하면 담당 년도, 학기의 수강했던 모든 과목을 볼 수 있다.
2. 이수 구분별 학점 내역을 볼 수 있다.
3. 2018년도 1학기 수강신청을 할 수 있다.
4. 2018년도 1학기 수강신청한 내역을 볼 수 있다.

인증자는 yjlee 로 ROLE_ADMIN을 주었다.

패스워드는 yjlee이다.

# 코드설명
 
  ## controller 
              - HomeController : 경로가 /인 페이지를 처리하는 컨트롤러이다.

              - LoginController : 경로가 /login인 페이지를 처리하는 컨트롤라로 error가 있을시 eroor도 처리한다.
              - OfferController : Offer객체를 이용하는 모든 페이지를 처리한다. 직접 처리하지 않고 OfferService객체에 위임한다.

##         dao 
             - OfferDAO : MySQL과 연결하여 query문을 전달하고 결과를 받아오는 모든 처리를 한다.
        
   ##  filter 
            - TestFilter : DispatcherServlet에 request가 가기 전에 request를 검사한다.

  ##    model
            - Offer : 데이터베이스에 저장할 변수들을 선언한다.

  ##   service
            - OfferService : 기능적인 일을 담당하며 이 프로그램에서는 DAO에게 위임한다.

##        view 
            - courseListPrint : 학년 학기별 수강한 과목들 리스트가 출력된다.
            - enrollment : 수강신청하는 란을 출력한다.
            - enrollmentcreated : 수강신청이 완료되었다는 메세지가 출력된다.
            - enrollmentRead : 수강신청한 내용이 출력된다.
            - home : 시작화면
            - login : 인증되지 않은 사용자가 접근 할 시 나오는 로그인 페이지다.
            - offers : 년도, 학기별로 이수학점과 링크가 출력된다.
            - showCreditbyDivide : 이수과목구분별학점과 총학점이 출력된다.
         