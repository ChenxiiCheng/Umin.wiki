## Server APIs Document
> type!: must give this field; type?: this field is optional
### 1. User
- Create normal user: `createUser(user: {email: string!, nickname: string?, password: string!})`
  - Response: user: UserEntity
- Create admin user: `createAdminUser(user: {email: string!, nickname: string?, password: string!})`
  - Response: user: UserEntity
- Create super user: `createSuperUser(user: {email: string!, nickname: string?, password: string!})`
  - Response: user: UserEntity
- Get user by email: `getUserByEmail(email: string!)`
  - Response: user: UserEntity
- Get all users(including normal user, admin user, super user): `getAllUsers()`
  - Response: user[]: [UserEntity]
- Update user profile: `updateUserInfo(user: {email: string!, nickname: string?, password: string!})`
  - Response: user: UserEntity
- Login: `login(user: {email: string!, password: string!})`
  - Response: {user: UserEntity, token: string}
