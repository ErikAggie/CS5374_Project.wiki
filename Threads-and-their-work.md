Threading is one of those concepts that relatively easy to understand, but often terribly hard to implement correctly. Threads, you see, are separate entities: the only way for them to know what each other is doing is to pass messages (and I'm including waiting on a thread to complete as "passing message") or share objects. But since one thread doesn't know where another thread is at any given moment, it can't blindly make changes to an object the two threads share.

That's where [locks](Deadlocks-in-Java) come in. But before you can share objects between threads, you must have more than one thread. Java supports this as a two-step process: creating threads and giving them work.

(While this may seem like extra work at first, it's important to, where possible, reuse threads. Threads may be lightweight processes, but they aren't free, either. Re-using a thread saves Java from a fair amount of teardown and creation work...and it also lets you manage how much work can happen simultaneously.)

## Runnables and Callables ##
`Runnable` and `Callable` are the basic classes for creating work for a thread. Once you create one, you can give it to a thread to execute. That thread might be an established thread (such as Swing's GUI thread; you assign work to that thread via `SwingUtilities.invokeLater(Runnable)` and `SwingUtilities.invokeAndWait(Runnable)`), or it might be a thread group of some kind.

The difference between a Runnable and Callable is that Callable can return a value (which you can access after the Callable finishes), and Callable can pass exceptions back. See (this article)[https://javarevisited.blogspot.com/2016/08/useful-difference-between-callable-and-Runnable-in-Java.html] for more detail. 

## ExecutorService ##
While you can create your own threads directly, a better method is to use [ExecutorService](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ExecutorService.html) to create threads for you. `ExecutorService` can create single worker threads, thread pools, and other types of info. Like `SwingUtilities`, you pass a `Runnable` or `Callable` object to one of these executors to have them worked on a separate thread.