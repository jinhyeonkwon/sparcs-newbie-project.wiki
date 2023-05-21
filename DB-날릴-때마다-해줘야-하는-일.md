## 방법
- pgAdmin 사용하기
- docker에서 terminal 넣고 직접 쿼리 넣기 (정말 화남)

## Role
- 현재로서는 DB migrate할 때 값을 넣어주는 코드가 없다. 하지만 적절한 role 값이 없으면, 회원가입 시 일반 유저를 추가하는 데 문제가 생긴다.
- (1, "regularUser"), (2, "bannedUser"), (3, admin)

## User
- 현재로서는 DB migrate할 때 admin 계정을 넣을 방법이 없다. roleId가 3인 user를 직접 넣어주자.
