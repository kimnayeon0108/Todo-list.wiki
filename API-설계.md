# Todo-list API

### 전체보기

- url : **/api/todolist**
- method : **GET**

- Response Body:
    ```json=
    {
        "success": "true",
        "data": {
            [
                {
                    "id": 1,
                    "columnName": "TODO",
                    "cards": [
                        {
                            "id": 1,
                            "title": "GitHub 공부하기",
                            "content": "add, commit, push",
                            "author": "roach"
                        },
                        {
                            "id": 2,
                            "title": "블로그에 포스팅할 것",
                            "content": "GitHub 공부내용",
                            "author": "roach"
                        }
                    ]
                },
                {
                    "id": 2,
                    "columnName": "PROGRESS",
                    "cards": [
                        {
                            "id": 3,
                            "title": "모던 자바스크립트 예제 실습",
                            "content": "자바스크립트!",
                            "author": "roach"
                        },
                        {
                            "id": 4,
                            "title": "리액티브 자바",
                            "content": "Reactive Java!!!",
                            "author": "Joshua"
                        }
                    ]
                },
                {
                    "id": 3,
                    "columnName": "DONE",
                    "cards": [
                        {
                            "id": 5,
                            "title": "Done Card",
                            "content": "Done!",
                            "author": "yeon"
                        }
                    ]
                }
            ]
        },
        "error": "null"
    }
    ```

### 카드 등록

- url : /api/todolist/columns/{columnId}/cards
- method : **POST**
- request body:

    ```json=
    {
        "title": "Done Card",
        "content": "Done!",
        "author": "yeon"
    }
    ```
- response body: 

    ```json=
    {
        "success": "true",
        "data": {
            "id": 5,
            "columnId": 1,
            "title": "Done Card",
            "content": "Done!",
            "author": "yeon"
        },
        "error": "null"
    }
    ```

### 카드 수정

- url : /api/todolist/columns/{columnId}/cards/{cardId}
- method : **PUT**
- request body:
    ```json=
    {
        "title": "modified title",
        "content": "modified content",
        "toColumnId"?: 3  
    }
    ```
- response body: 
    ```json=
    {
        "success": "true",
        "data": {
            "id": 5,
            "columnId": 1,
            "title": "modified title",
            "content": "modified content",
            "author": "yeon"
        },
        "error": "null"
    }
    ```

### 카드 삭제

- url : /api/todolist/columns/{columnId}/cards/{cardId}
- method : **DELETE**
- response body: 
    ```json=
    {
        "success": "true",
        "data": "null",
        "error": "null"
    }
    ```

### 활동 내역 조회

- url : /api/todolist/logs
- method : **GET**
- response body: 
    ```json=
    {
        "success": "true",
        "data": [
            {
                "id": 1,
                "user": "roach",
                "action": "update",
                "toColumnName": "TODO",
                "fromColumnName": "TODO",
                "card": {
                    "id": 1,
                    "title": "HTML/CSS 공부하기"
                },
                "createdTime": "2021-07-08 21:00:01"
            }
        ],
        "error": "null"
    }
    ```

### 에러 response

```json=
{
    "success": "false",
    "data": "null",
    "error": {
        "errorCode": 400,
        "errorMessage": "Bad Request!😡"
    }
}  
```