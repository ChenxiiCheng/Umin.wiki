## Server APIs Document
> type!: must give this field; type?: this field is optional
### 1. User
- Create normal user: `createUser(user: {email: string!, nickname: string?, password: string!})`
- Create admin user: `createAdminUser(user: {email: string!, nickname: string?, password: string!})`
- Create super user: `createSuperUser(user: {email: string!, nickname: string?, password: string!})`
- Get user by email: `getUserByEmail(email: string!)`
- Get all users(including normal user, admin user, super user): `getAllUsers()`
