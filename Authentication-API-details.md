# The auth details

## /auth

### Input

```
username: string
password: string
```

### Output

```
{
    "user": {
        "id": Integer,
        "username": string,
        "authorities": Array<String> (USER,ADMIN)
    },
    "token": string
}
```
---
 
## /registers

### Input

```
{
    "username" : string,
    "password" : string,
    "sex" : string,
    "firstname" : string,
    "lastname" : string,
    "email" : string@string
}
```

### Output 

```
Registration successful
```