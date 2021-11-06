# Welcome to the TodoList2_backend wiki!

These are all endpoints of this project.
---
## Authentication part

*Authentication use JWT technique*

| endpoint | method | usage | 
|----------|--------|-------|
| `/auth`    | POST   | perform login action |
| `/registers` | POST | perform register action |

---

## Todo Part

*the endpoint below requires you to log in as a user role*

here a mock user for this project

```
username : oat431
password : Saha6462
```

| endpoint | method | usage |
|----------|--------|-------|
| `/users/{id}`    | GET   | Get personal Data |
| `/todos/{id}` | GET | Get todolist details |
| `/todos/{id}` | DELETE | Delete the selected todolist |
| `/todos/{id}` | PUT | update todolist details |
| `/todos` | POST | create todolist details |

---

## Task part

*The endpoint below also require you to log in as a user role*

| endpoint | method | usage |
|----------|--------|-------|
| `/task/{id}`    | GET   | Get selected task details |
| `/task/{id}` | DELETE | Delete selected task details |
| `/task/{id}` | PUT | update selected task details |
| `/task/status/{id}` | PUT | Update selected task status |
| `/task` | POST | create task |