 http://localhost:8080/register
 post-{
  "username": "user1",
  "password": "password123",
  "role": "USER"
}
 http://localhost:8080/login
 post-{
  "username": "admin",
  "password": "admin123"
}
GET http://localhost:8080/profile
 get-
 mvn spring-boot:run
 Key: Authorization
Value: Bearer YOUR_TOKEN