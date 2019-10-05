category.js - Base categories; array of goals as children

goal.js - Base goals; child of category; array of tasks as children

task.js - Base tasks with completion targets; child of goal; has tasktimelines as children

user.js - Base user information with login details; has usergoals as children

userGoal.js - Goals selected by the user; is a child of User and Goal; has tasktimeline entries as children.

taskTimeline.js - Task timeline entries where user completed a task for a particular date; is a child of Task and userGoal (ties back to goal and user).