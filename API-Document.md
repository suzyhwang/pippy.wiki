# 👩🏻‍💻 [API 연결 링크](https://iysh321.gitbook.io/pippy/)
### User
<table>
  <tr>
    <td>GET</td>
    <td>/user/userinfo</td>
    <td>유저 정보</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/user/signout</td>
    <td>로그아웃</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>/user/signin</td>
    <td>로그인</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>/user/signup</td>
    <td>회원가입</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>/user/userdelete</td>
    <td>회원탈퇴</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>/user/edit</td>
    <td>유저 정보 수정</td>
  </tr>
  <tr>
  <td>PUT</td>
  <td>/user/editpassword</td>
  <td>비밀번호 변경</td>
  </tr>
</table>

### Post
<table>
  <tr>
    <td>GET</td>
    <td>/post/:userid</td>
    <td>자신이 쓴 게시글 불러오기</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/post/:F4FId</td>
    <td>팔로우 게시글 불러오기</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>/post/write</td>
    <td>게시글 쓰기</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>/post/delete</td>
    <td>게시글 삭제</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>/post/edit</td>
    <td>게시글 수정</td>
  </tr>
</table>

### Comment
<table>
  <tr>
    <td>GET</td>
    <td>/comment/:postid</td>
    <td>게시글의 댓글 불러오기</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>/comment/write</td>
    <td>댓글 쓰기</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>/comment/delete</td>
    <td>댓글 삭제</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>/comment/update</td>
    <td>댓글 수정</td>
  </tr>
</table>

### Like
<table>
  <tr>
    <td>GET</td>
    <td>/like/read</td>
    <td>좋아요 불러오기</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>/like/:userid</td>
    <td>좋아요 추가</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>/like/delete</td>
    <td>좋아요 삭제</td>
  </tr>
</table>