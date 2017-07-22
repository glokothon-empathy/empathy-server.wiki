API
아이디어
    리스트 
        GET /ideas
    상세정보
        GET /ideas/{id}
    추가
        POST /ideas
    삭제
        DELETE /ideas
    수정
        PUT /ideas

댓글
    리스트
        GET /ideas/{id}/comments
    추가 
        POST /ideas/{id}/comments
    삭제 
        DELETE /ideas/{id}/comments/{id}
    수정 
        PUT /ideas/{id}/comments/{id}

아이디어를 공감한 유저
    추가 
        POST /ideas/{id}/empathy  
    삭제
        DELETE /ideas/{id}/empathy/{id}
    리스트 - 보류

조인한 유저
    추가
        POST /ideas/{id}/join
    삭제
        DELETE /ideas/{id}/join
    리스트
        GET /ideas/{id}/join

유저
    상세정보 - 상세 프로필 
        GET /users/profiles
    추가(가입)
        POST /users
    수정(정보 수정)
        PUT /users/profiles
        
    유저 활동 이력
        GET /users/history


