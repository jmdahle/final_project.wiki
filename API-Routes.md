## API Routes

### Get routes
* /api/category - returns all categories
* /api/goal - returns all goals
* /api/goal/{goal_id} - return the goal matching {goal_id}
* /api/goal/cat/{category_id} - return all goals matching {category_id}
* /api/task - return all tasks
* /api/task/{goal_id} - return all tasks matching {goal_id}
* /api/usergoal/user/{user_id} - return all goals for user matching {user_id}
* /api/user/{user_id} - return user details
* /api/tasktimeline/{task_id}/{usergoal_id} - return timeline entries for a usergoal and task, sorted by date (ascending)

### Post routes
* /api/category - adds a new category
* /api/goal - adds a new goal
* /api/task - adds new task
* /api/user - adds a new user (register)
* /api/user/login - logs in user
* /api/usergoal - adds a new usergoal
* /api/email - sends a registration email
* /api/tasktimeline - adds a tasktimeline entry
* /api/email - sends the welcome email

### Put routes
* /api/usergoal/goalpercent/{usergoal_id}/{pct} - update usergoal with the goal completion percentage

### Delete routes
* /api/tasktimeline - removes the tasktimeline entry (and removes reference in parents - task and usergoal