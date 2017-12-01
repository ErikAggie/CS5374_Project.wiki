For my project I will create a static analysis tool that can scan Java source files and find potential deadlocks. My plan of attack is as follows.

### 1. Detect code blocks ###
The first task is to find coding blocks (i.e. code between `{` and `}`). This will define what's inside a class, method, `synchronized` block, etc. This will be done recursively, so that the block representation will contain all the blocks enclosed inside that block.

**ETA: Release 1 (Sep 30, 2017)**

### 2. Categorize classes, methods, and other blocks ###
Once the program has found coding blocks, we need to discover what those blocks represent. In particular, we need to spot `synchronized` blocks, try/catch/finally (to detect whether locks are released or not) as well as `Callable`'s `call()` and `Runnable`'s `run()` method and save them as thread start points.

(Note that in the original proposal I considered it important to find where thread groups are created (i.e. calls to `ExecutorService` methods). In reality, spotting the code for a Runnable/Callable object is sufficient, since those represent the code actually run on another threads.)

**ETA: Release 2 (Oct 31, 2017)**

### 3. Walk through code ###
The idea here is to walk through a thread's execution (including all branches) in order to spot where locking and unlocking happens. This was originally slated for November, but with the simplifying of thread creation compared to the original proposal I'm hoping to finish this earlier.

**ETA: Release 2/3 (10/31/2017 or 11/30/2017)**

### 4. Observe locking/unlocking and uncover potential deadlocks ###
The real meat of the project. While walking through a code's execution the tool will observe where locks are acquired (synchronized block, various `lock()` methods, etc.) and and released (synchronized block ends, `unlock()`, etc.) and compare the results of all the threads. If two threads lock objects in different orders, a potential deadlock will be reported.

**ETA: Release 3 (December 6, 2017)**