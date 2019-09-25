## API Routes

### Get routes
* /api/category - returns all categories
* /api/goal - returns all goals
* /api/goal/{goal_id} - return the goal matching {goal_id}
* /api/goal/cat/{category_id} - return all goals matching {category_id}
* /api/task - return all tasks
* /api/task/{goal_id} - return all tasks matching {goal_id}

### Post routes
* /api/category - adds a new category
* /api/goal - adds a new goal
* /api/task - adds new task
* /api/user - adds a new user (register)
* /api/user/login - logs in user