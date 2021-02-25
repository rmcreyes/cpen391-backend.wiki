# Signup
**POST** `{{URL}}/api/user/signup`

**JSON Body**:
| key | type | require? |
|-----|-------|----------|
| firstName | string | required |
| lastName  | string | required |
| email | email | required |
| password | string | required |

**Responses**
<details>
<summary>Success response</summary>

```js
// 201
{
    "userId": "<userId>",
    "email": "<email>@<email>.com",
    "token": "<token>"
}
```
</details>
<details>
<summary>Failed response</summary>

```js
// 422
{
    "message": "Invalid inputs"
}
```

```js
// 422
{
    "message": "User exists already, please login"
}
```

```js
// 500
{
    "message": "Signing Up failed, please try again"
}
```

```js
// 500
{
    "message": "Could not create user"
}
```
</details>

<details>
<summary>Example request and response</summary>

```
curl --location --request POST 'http://localhost:8080/api/user/signup' \
--data-raw '{
    "firstName": "firstTest",
    "lastName": "lastTest",
    "email": "test1@test.com",
    "password": "test"
}'

// 201
{
    "userId": "60319420fed4eb307cd33e39",
    "email": "test1@test.com",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI2MDMxOTQyMGZlZDRlYjMwN2NkMzNlMzkiLCJlbWFpbCI6InRlc3QxQHRlc3QuY29tIiwiaWF0IjoxNjEzODYxOTIwLCJleHAiOjE2MTM4NjU1MjB9.rZCh8m6plYjOtwUi-PbeT8rXQu-6G-LQLmIwbTgFbBk"
}
```
</details>
