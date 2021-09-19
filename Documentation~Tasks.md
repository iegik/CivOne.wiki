Unlike many other programs, the CivOne code is not "immediate". That is, to make something happen, you do _not_ merely execute some code, wait for it to finish, and then continue.

CivOne has a "task" system. Any action is implemented as a task. A task is created and placed in a queue. The task is executed,
and then "completed". On completion, the task can execute further code, fire off follow-on tasks, etc.

A common action is to produce a popup prompt to the user. For example, I added the dialog prompt for when a unit 
attacks another at limited strength. You can see the full commit [here](https://github.com/fire-eggs/CivOne/commit/0b6e2ded039f8122f0e7119988ad2df64e40e8d2#diff-25d902c24283ab8cfbac54dfa101ad31), but these are the primary steps I followed:

1. In BaseUnit.cs is the "MoveTo" logic. This is executed when (e.g.) the user moves a unit via the GameMap UI.
2. I added code to detect the "weak attack" scenario, and added a task to show the dialog. This task was added
   to the queue:
	`GameTask.Enqueue(Show.WeakAttack())`
3. SWY has all Show task creation in Show.cs, I added the creation of the new task there:
	`WeakAttack() => new Show(new WeakAttack())`
4. I created a new Dialog instance, WeakAttack.cs.
5. SWY has menus created in the FirstUpdate() method. [This dialog required a yes/no response.]
6. When the user finishes the dialog, the task's Continue method is invoked. In this case, I then made a "callback"
   to the BaseUnit.cs method to continue the unit processing.

A task can have a "follow-on" task. By adding this follow-on task to a task's "Done" property, a sequence of tasks can
be executed.

For instance, City Status updates may require multiple tasks: 1. Show the "newspaper"; 2. Update the city view; 3. Goto the
City Panel to change production.


***

TODO: Some parts requiring a better understanding or more info:
- What is the difference between `GameTask.Enqueue` and `GameTask.Insert`?
- What is an example of a "looped" task?

