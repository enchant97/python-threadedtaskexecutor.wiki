these examples use the same import method:
```python
from threaded_task_executor import Task_Queue, Task
```
***
## Using add_task() function
```python
tasks = Task_Queue()

tasks.add_task(Task(print, args=("test 1")))
tasks.add_task(Task(print, args=("test 2")))
```
## Using @add_from_func() _requires >=1.1_
```python
tasks = Task_Queue()

@tasks.add_from_func()
def add(a, b):
    print(a + b)
add(1, 4)
```