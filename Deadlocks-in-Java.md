## What's a Deadlock? ##
A deadlock occurs when two threads attempt to acquire locks in different orders. For example, if thread A acquires lock L1, thread B acquires lock L2, and then A tries to lock L2 and B tries to lock L1, both threads will block indefinitely. While an experienced developer with IDE support (i.e. the ability to attach to a running process) can decipher a deadlock after one happens, rooting out potential deadlocks out during design/implementation (or if the delivered program is running off-site) is much more difficult. In addition, untangling potential deadlocks in delivered code can be quite expensive.

For my project, I’ll investigate uncovering deadlocks in Java via static analysis. A static analysis tool can greatly assist a developer avoid deadlocks by looking for potential deadlocks between threads—that is, places in threads where locking happen in different orders.

## Ways to lock in Java ##
Note that what's here isn't meant to be a comprehensive list, but it should cover the most common locking techniques in Java. I used [this page](http://winterbe.com/posts/2015/04/30/java8-concurrency-tutorial-synchronized-locks-examples/) as a reference for this section.

### synchronized keyword ###
The easiest to use, and likely the most common, is the `synchronized` block. It looks like this:

    synchronized(object) {
       ...
    }

You can also synchronize methods:

    public synchronized void test(...)
    {
       ...
    }

The beauty of `synchronized` is that it's set-and-forget: once you exit the block protected by `synchronized`, the lock is automatically released.

### ReentrantLock ###
One danger with synchronized is that it will always block if the object is already locked by another thread. `ReentrantLock` gives you the option to check a lock's state without blocking by using the `tryLock()` method. If the lock isn't available, the code can do something else rather than waiting.

With `ReentrantLock` and all locking done without using `synchronized` blocks, it's vital to unlock the lock once you don't need it anymore. In particular, you must guard against exceptions causing you to fall out of your code block. Use a finally block to prevent this:

    ReentrantLock lock = ...;
    try
    {
       lock.lock();
       ...
    }
    finally
    {
       lock.unlock();
    }

### ReadWriteLock ###
This lock allows for more fine-grained control over locking. The thinking goes like this: if all you want to do is read information from a protected object, there's no issue if other threads want to read, as well. But anyone wanting to _write_ to that object needs to act alone. `ReadWriteLock` give you this added flexibility with it's `readLock()` and `writeLock()` methods.

### StampedLock ###
`StampedLock`, introduced in Java 8, adds a different way to lock without blocking. When you call `tryOptimisticRead()`, for example, the call returns immediately. The trick, though, is that you have to _validate_ the lock before you use it. This one likely won't be covered by my project.