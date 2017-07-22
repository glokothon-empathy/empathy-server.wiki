## 아이디어
|name|method|resource|
|:---|:---|:---|
| 추가 | POST | /ideas |
| 수정 | PUT | /ideas/{idea_id} |
| 삭제 | DELETE | /ideas/{idea_id} |
| 리스트 | GET | /ideas |
| 상세정보 | GET | /ideas/{idea_id} |

## 아이디어 댓글
|name|method|resource|
|:---|:---|:---|
| 추가 | POST | /ideas/{idea_id}/comments |
| 수정 | PUT | /ideas/{idea_id}/comments/{comment_id} |
| 삭제 | DELETE | /ideas/{idea_id}/comments/{comment_id} |
| 리스트 | GET | /ideas/{idea_id}/comments |

## 아이디어를 공감한 유저
|name|method|resource|
|:---|:---|:---|
| 추가 | POST | /ideas/{idea_id}/empathy |
| 삭제 | DELETE | /ideas/{idea_id}/empathy - 보류 |
| 리스트 | GET | /ideas/{idea_id}/comments |

## 아이디어에 참여할 유저
|name|method|resource|
|:---|:---|:---|
| 추가 | POST | /ideas/{idea_id}/join |
| 삭제 | DELETE | /ideas/{idea_id}/join |
| 리스트 | GET | /ideas/{idea_id}/join |

## 유저
|name|method|resource|
|:---|:---|:---|
| 추가(가입) | POST | /users - 보류 |
| 로그인 | POST | /users/login - 보류 |
| 수정(정보 수정) | PUT | /users/profiles - 보류 |
| 상세정보(상세 프로필) | GET | /users/profiles?owner={user_id} |
| 유저 활동 이력 | GET | /users/history |

