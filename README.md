1. node app.js
![server](public/img/node_app.png)
2. test API register
post: http://localhost:3000/auth/register
body -> raw: {"username": "admin", "password":"12345"}
![API](public/img/register.png)

- check in database
![Mongo](public/img/database_register.png)
3. test API login
post: http://localhost:3000/auth/login
body -> raw: {"username": "admin", "password":"12345"}
![API](public/img/login.png)

- check in database
login thanh cong
![Mongo](public/img/database_login.png)

3. test API logout
![Logout](public/img/logout.png)

4. Protected Router 
get: http://localhost:3000/auth/profile
- sau khi login thanh cong
![Login](public/img/sau_login.png)

- sau khi logout thanh cong
![logout](public/img/sau_logout.png)