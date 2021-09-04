## User
|  |   |  |
|---|---|---|
| GET | /user/:userid  | 유저 정보  |
| GET | /user/signout | 로그아웃  |
|  POST | /user/signin  | 로그인  |
|  POST| /user/signup  | 회원가입  |
| DELETE  | /user/userdelete  | 회원탈퇴  |
| PUT  | /user/edit  | 유저 정보 수정  |
|  PUT | /user/editpassword  | 비밀번호 변경  |

### Post
|  |   |  |
|---|---|---|
| GET | /post/:userid  | 자신이 쓴 게시글 불러오기  |
| GET | /post/:F4FId | 팔로우 게시글 불러오기  |
|  POST | /post/write  | 게시글 쓰기  |
| DELETE  | /post/delete  | 게시글 삭제  |
| PUT  | /post/edit  | 게시글 수정  |

### Comment
|  |   |  |
|---|---|---|
| GET | /comment/:postid  | 게시글의 댓글 불러오기  |
| POST | /comment/write | 댓글 쓰기  |
| DELETE  | /comment/delete  | 댓글 삭제  |
| PUT  | /comment/update  | 댓글 수정  |

### Like
|  |   |  |
|---|---|---|
| GET | /like/read  | 좋아요 불러오기  |
|  POST | /like/:userid | 좋아요 추가  |
| DELETE  | /like/delete  | 좋아요 삭제 |