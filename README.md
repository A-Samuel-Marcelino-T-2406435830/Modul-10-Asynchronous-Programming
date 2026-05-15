# Module 10 - Asynchronous Programming

![Exp 1.2](assets/images/experiment-1-2.png)

As seen in the picure, `hey hey` prints out first before `howdy!` and `done!`, even though in `fn main()`, the `hey hey` `println!` is after the `howdy!` and `done!`. This happens because `hey hey` is not part of the async block's task. 

Inside `spawner.spawn(...)`, `howdy!` and `done!` are Futures packaged as tasks. These tasks doesn't execute at the async block, but rather it is dropped into the `ready_queue` channel. This basically means: When the async block finishes packaging the tasks, `fn main()` continues to run the code sequentially until we eventually end up at `hey hey`, which is immediately printed. 

The tasks at the async block doesn't actually start running until `fn main()` arrives at `executor.run();`. Once it is called, the executor wakes up and pulls the tasks of the queue and calls `poll` for the first time. This is when the tasks are executed, printing `howdy!` and `done!`.

