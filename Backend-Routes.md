## HTML

***

* `GET /` `StaticPagesController#root`


## API Endpoints

***
### **`users`**
* `POST /api/users` - sign up

### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`lists`**
* `GET api/lists` - return all lists to populate nav bar
* `GET api/lists/:id` - return all tasks on the list.
* `POST api/lists` - create a new list
* `DELETE api/lists/:id` - delete a list
* `PATCH api/lists/:id` - edit a list

### **`tasks`**
* `GET api/tasks/:id` - return details for a given task
* `POST api/tasks` - create a new task
* `DELETE api/tasks/:id` - delete a task
* `PATCH api/tasks/:id` - edit a task
* `GET api/tasks/search` - return list of tasks that match search query
