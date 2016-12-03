# Spring MVC Homework2
## src
### controller
* HomeController.java

 db에서 데이터를 읽어와 구분에 따라 과목들을 구분하여 sumDivision List로 저장하여 home.jsp로 넘겨준다.

 db에서 데이터를 읽어와 이수한 총 학점을 total 변수에 저장하여 home.jsp로 넘겨준다.
 
 db에서 데이터를 읽어와 설정한 학년과 학기에 따라서 수강한 과목을 semesterList로 저장하여 home.jsp로 넘겨준다.
* CourseController.java

 home.jsp에서 학기 성적의 상세보기를 클릭하였을 경우에 getCourseByYearSemester List에 해당 학기에 수강한 과목들을 저장하여 course.jsp로 넘겨준다.
* TakingCourseController.java

 home.jsp에서 수강신청을 클릭하였을 경우에 수강신청 할 수 있는 과목들이 있는데 그 과목들 중에 신청하기 버튼을 누를 경우에 눌린 과목을 db에 추가해준다.

### DAO
* CourseDAO
 DB에서 정보를 가져오기 위한 클래스로 쿼리문장을 설정해준다.
 
 getRowCount()  - 몇개의 과목을 지금까지 들었는지 알 수 있게해준다.
 getSumCredit() - 현재까지 이수한 학점의 총합을 계산.
 getCourse() - 지금까지 들은 모든 과목을 가져옴.
 getCourseByYearSemester(int year, int semester) - 년도와 학기 설정에 따른 해당 학기에 수강한 과목을 가져옴.
 getDivisionSum() - 분류에 따른 과목을 가져옴.
 getYearSemesterSum() - 년도와 학기 그리고 그 학기에 들은 총점을 구분지어 가져옴.
 insert(Course course) - db에 과목을 추가.

* CourseMapper

### model
* Course.java

 과목의 정보(id, 연도, 학기, 과목코드, 과목명, 구분, 학점)를 담기위한 클래스

### service
* CourseService.java

 Course를 관리하기 위한 클래스로, getCurrent()로 과목의 정보를 가져오기, getDivisionSum()으로 구분별로 과목을 나누어 가져오기, getSumCredit()으로 이수 학점 저장, getSemesterList()으로 특정 학년, 학기와 그 학기에 수강한 학점의 수를 저장, getCourseByYearSemester(int year, int semester)로 특정 학년, 학기에 들은 과목 가져오기를 하는 메소드가 있다.

## WebContent
### view
* home.jsp 

 db에 입력된 연도와 학기별로 수강한 총 학점 수가 나오고 상세버튼을 클릭하면 courseController를 호출하도록 한다.

 HomeController로 부터 넘겨받은 sumDivision 으로부터 각 과목 구분에 따른 수강학점을 보여준다.
* course.jsp

 클릭된 해당 연도와 해당 학기에 수강한 과목들의 정보를 연도, 학기, 과목코드, 과목명, 구분, 학점 순으로 보여준다.
* takingcourse.jsp

 4개의 신청할 수 있는 과목을 예시로 만들어 두었고, 신청하기를 누르면 TakingCourseController의 /takingcourse_register가 매핑된 메소드를 호출하도록 연결해주었다.
* takingcourse_register.jsp

 신청하기버튼이 눌린 과목의 정보를 다시 한 번 확인할 수 있도록 출력해준다.