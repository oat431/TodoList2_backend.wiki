# Todo Part API Details

*define `id` as a todo list id*

## todos/{id} (GET method)



### Input : no input

### Output

```
{
    "todoName": string,
    "created": Date (format as String ) <"yyyy-MM-ddTHH:MM:SS.mmm+00:00,
    "lastUpdate": Date (format as String ) <"yyyy-MM-ddTHH:MM:SS.mmm+00:00,
    "task": Array<TodoTask>
}

```

---

## /todos/{id} (Delete method)

### Input : No input require

### Output 

`The todolist has been successfully deleted`

---

### /todos (Post method)

### Input 

```
{
    "todoName" : string,
    "creatBy" : Integer ( define this id as a user id)
}
```

### Output

`Todo list created`

---

## /todos/{id} (Put method)

### Input 
```
{
    "todoName" : string,
    "creatBy" : Integer ( define this id as a user id)
}
```

### Output
`The todolist has been successfully updated`