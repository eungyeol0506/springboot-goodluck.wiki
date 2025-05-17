## 트러블슈팅

### 현상
작성/수정의 form을 따로 나누었으나 필드마다 개별로 유지보수기에 어려움이 있어서 th:fragment를 사용하여 모듈화를 시도하였다.

하지만 이게 화근인지 파라미터 MultipartFile이 아예 null로 들어오게 되었다.

### 문제 원인
![스크린샷 2025-05-16 213834](https://github.com/user-attachments/assets/b26008d9-2f30-4f0a-a739-f5faa95448a8)

form 태그 내 enctype이 무시되어서 아예 multipart 요청으로 날라가지 않았다.

아마 th:action과 th:object 속성을 같이 사용해서 문제가 발생하는 것으로 추정되었다.

th:enctype을 사용했음에도 문제현상은 지속되었다....

### 해결
form태그를 직접 작성하는 방향으로 변경하였다. 

layout과 필드는 어느정도 공유될 수 있으나 전송할 주소가 아예 다르기 때문에 다른 form으로 작성을 해주었다.

이 때 action 주소변수를 고정으로 적었다...
`regist`
``` html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
    <head>
        <meta charset="UTF-8">
        <meta http-equiv="Content-Type" content="text/html" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Good Luck</title>
        <!-- Bootstrap CSS -->
        <link href="https://cdn.jsdelivr.net/npm/bootswatch@5.3.0/dist/minty/bootstrap.min.css" rel="stylesheet">
        <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.6.4/jquery.min.js"></script>
    </head>

    <body>
        <!-- 레이아웃 헤더 -->
        <div th:replace="~{layout/header :: header}"></div>
        <!-- 카드 컴포넌트 -->
        <div class="container d-flex justify-content-center align-items-center">
            <div class="card mt-4 mb-3"  style="width: 100%; max-width: 800px;">
                <h3 class="card-header">회원가입</h3>

                <form th:action="@{/regist}"
                        method="post"
                        enctype="multipart/form-data">

                    <div th:insert="~{user/fragment/imageFields :: imgFields(image=null)}"></div>

                    <div th:object="${registRequest}" class="mb-4">
                        <div th:insert="~{user/fragment/userFields :: registFields}"></div>
                    </div>

                    <!-- 알림 메시지 -->
                    <div clsss="mb-4" th:replace="~{notice :: noticeBox(${notice})}"></div>

                    <div class="d-grid gap-2 mb-4 me-3 ms-3">
                        <button type="submit" class="btn btn-primary" >가입하기</button>
                    </div>
                </form>
            </div>
        </div>
    </body>

    <script type="module">
        모듈 생략
    </script> 
</html>
```

`profile edit`
``` html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
    <head>
        <meta charset="UTF-8">
        <meta http-equiv="Content-Type" content="text/html" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Good Luck</title>
        <!-- Bootstrap CSS -->
        <link href="https://cdn.jsdelivr.net/npm/bootswatch@5.3.0/dist/minty/bootstrap.min.css" rel="stylesheet">
        <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.6.4/jquery.min.js"></script>
    </head>
    <body>
        <!-- 레이아웃 - 헤더 -->
        <div th:replace="~{layout/header :: header}"></div>
        <!-- 카드 컴포넌트 -->
        <div class="container d-flex justify-content-center align-items-center">
            <div class="card mt-4 mb-3"  style="width: 100%; max-width: 800px;">
                <h3 class="card-header">프로필 수정</h3>
                
                <form th:action="@{/profile/form}"
                        method="post"
                        enctype="multipart/form-data">

                    <div th:insert="~{user/fragment/imageFields :: imgFields(image=${editRequest.imageFullPath})}"></div>
                    
                    <div th:object="${editRequest}" class="mb-4">
                        <div th:insert="~{user/fragment/userFields :: editFields}"></div>
                    </div>

                    <!-- 알림 메시지 -->
                    <div clsss="mb-4" th:replace="~{notice :: noticeBox(${notice})}"></div>

                    <div class="d-grid gap-2 mb-4 me-3 ms-3">
                        <button type="submit" class="btn btn-primary" >등록하기</button>
                    </div>
                </form>
            </div>
        </div>

        <script type="module">
            모듈 생략
        </script>     
    </body>
</html>
```

이런식으로 전송할 필드 값만 따로 object로 구분하고, fragment를 생성해서 insert하도록 변경하였다.

### 고민점
타임리프를 사용하긴 하였으나 미숙하게 사용하고 과도한 fragment화가 만든 이슈였다. 하루 내내 수정하였다.

현재 고민은 th:insert를 사용하기 때문에 div 중첩이 매우 많아진다... th:replace를 사용해서 수정해보는 방안을 고민중이다.

아무튼 사용자 이미지가 저장되지 않은 이유는 해결되어서 이제 List<MultipartFile>이 전송되지 않는 이유를 찾아야한다.