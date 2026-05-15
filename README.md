# Module 10 - Asynchronous Programming

![Exp 1.2](assets/images/experiment-1-2.png)

As seen in the picure, `hey hey` prints out first before `howdy!` and `done!`, even though in `fn main()`, the `hey hey` `println!` is after the `howdy!` and `done!`. This happens because `hey hey` is not part of the async block's task. 

Inside `spawner.spawn(...)`, `howdy!` and `done!` are Futures packaged as tasks. These tasks doesn't execute at the async block, but rather it is dropped into the `ready_queue` channel. This basically means: When the async block finishes packaging the tasks, `fn main()` continues to run the code sequentially until we eventually end up at `hey hey`, which is immediately printed. 

The tasks at the async block doesn't actually start running until `fn main()` arrives at `executor.run();`. Once it is called, the executor wakes up and pulls the tasks of the queue and calls `poll` for the first time. This is when the tasks are executed, printing `howdy!` and `done!`.

-------

![many spawn](assets/images/many-spawn.png)
![many spawn 2](assets/images//many-spawn2.png)
Multiple spawn



![many spawn](assets/images/many-spawn_no-drop.png)
Multiple spawn, no drop

What happens here is that since we made 3 spawners, we made 3 async tasks. Each task is almost identical, which is printing `howdy!` and `done!`. Since the tasks are made sequentially (tasks 1, 2, 3) the program executes `hey hey` first and then `howdy!`, `howdy2!`, and `howdy3!`. These prints happens almost instantly. The next print happens after around 2 seconds, which are either `done!` or `done2!` or `done3!`. 

It can bee seen that in the first 2 screen captures, that the order of `done!` being printed isn't like `howdy!`. This happens because all of the `done!` are being "executed" for 2 seconds and they finish at almost the exact same time. Now, which `done!` finishes first or printed first is up to the OS, since the OS manages them within a microscopic time scope. 

For the second scenario: `drop(spawner)` means that the task queue is closed (dropped). This means when there are no tasks remaining, the executor knows that there will be no new tasks arriving since the queue is closed. Hence, the program successfully finishes and exits after executing the tasks.

If we remove `drop(spawner)`, this means the queue is still open even after all of the tasks are done. This means that we can still give more tasks to the queue. This situation causes the executor to stay active. This explains the screen capture where the program never exits. 

However, in this program, we don't have anymore tasks. The executor is kept waiting for a task that would never come. It will stay active indefinitely until we stop the program manually. 
