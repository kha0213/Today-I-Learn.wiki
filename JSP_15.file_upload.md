200215 JSP_15
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[cos.jar 다운로드장소](http://servlets.com/cos/)<br>
[multipartrequest 객체 생성자와 메소드](https://zewtion.tistory.com/287)<br>
## 1. con.jar 설치
<pre>
파일 업로드를 하기 위해 이용할 객체가 cos.jar이 있다. 위의 다운로드 장소에서 다운받고
WebContent/WEB-INF/lib 밑에 cos.jar을 복사 해주면 된다.
</pre>
## 2. file_upload 환경 구현
<pre>
form 태그를 이용하여 파일전송이 가능하다. form타입의 method를 post방식으로 해주고
enctype="multipart/form-data"를 해준다.
그다음 input type="file" 하면 된다. (submit시 파일전송됨)
</pre>

## 3. MultipartRequest 객체 생성자
<pre>
MultipartRequest 생성자
MultipartRequest(HttpServletRequest request,	// MultipartRequest : request로 넘어온 데이터와 
                                                   MultipartRequest하고 연결해야 한다.
String saveDirectory,	// 저장시킬 폴더의 위치 
int maxPostsize,	// 한 번에 올릴 수 있는 파일의 용량 (Byte단위)
String encoding,	// 파일 업로드의 타입("utf-8쓰자"
FileNamePolicy policy 	// 이름 중복 정책 - new DefaultFileRenamePolicy()
)
</pre>
메서드 <br>
<input type="text"/> <br>
getParameterNames() : file이 아닌 일반 데이터들의 파라미터 이름들을 Enumeration으로 가져온다. <br>
getParameterValues() : 폼에서 전송된 파라미터 값들을 배열로 가져온다. <br>
getParameter() : request에 들어 있던 파라미터값을(1개) 가져온다. <br>
<input type="file"/> <br>
getFileNames() : 파일을 여러개 업로드 할 경우 타입이 file이었던 파라미터 이름들을 Enumeration타입으로 가져온다. <br>
getFilesystemNames() : 서버에 올라온 이름(중복 처리가 된 이름) <br>
getOriginFIleName() : 클라이언트가 업로드 할 당시 사용했던 원본 이름 (중복 처리 전) <br>
getContentType() : 업로드 된 파일의 컨텐트 타입을 얻을 때 사용 <br>
getFile() : 서버에 업로드 된 파일 객체 자체를 반환하는 메서드 <br>


## 4.주의사항
MultipartRequest 객체를 사용하면 request 내장객체의 기능중 이용못하는 기능이 있다 <br>
대표적으로 getParameterName() <br>