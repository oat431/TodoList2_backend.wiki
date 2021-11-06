# Task Part API details

## /task/{id} (Get method)

### Input : no input require

### Output

```
{
    "taskName": string,
    "status": boolean,
    "created": Date (format as string) "yyyy-MM-ddTHH:MM:ss.mmm+00:00,
    "updateAt": Date (format as string) "yyyy-MM-ddTHH:MM:ss.mmm+00:00"
}
```

---

## /task/{id} (Delete method)

### Input : no input require

### Output

`Task has been delete`

---

## /task/{id} (Put method)

### Input

```
{
    "taskName" : string,
    "belongTo" : Integer ( Id define by Todolist id)
}
```

### Output

`successfully, Update a task`

---

## /task/status/{id} (put method)

### Input : no input require

### Output : `Status have been update`

---

## /task/{id} (Post method)

### Input


```
{
    "taskName" : string,
    "belongTo" : Integer ( Id define by Todolist id)
}
```

### Output

` successfully, Create a Task`

---