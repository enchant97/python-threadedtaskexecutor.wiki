```python
Task(func, callback=None, task_name="", args=(), kwargs={})
```
- func : the function that will be called when executed
- callback : function that will be run when the task has started and finished
    - callback("STARTED", task_name)
    - callback("FINISHED", task_name)
- task_name : the name of the task
- args : tuple of arguments that will be given to the function
- kwargs : dict of keyword arguments that will be given to the function

***

```python
Task_Queue(daemon=None, global_callback=None)
```
- daemon : (True, False, None) : Whether main thread has to wait for thread to finish before stopping main thread
- global_callback : (callable, None) : All tasks will use the global callback if none is provided in the Task _requires >=1.1_
- add_task(new_task) : Adds a new task obj, if there is no threads running will start one
- get_current_task() : Allows for the current task that is executing to be returned
- tasks_left() : Returns the number of tasks left to be completed, includes currently executing task if any.
- add_from_func(callback, task_name) : used as a decorator which acts as add_task() _requires >=1.1_