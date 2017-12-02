This is a listing of the limitations I'm aware of in the system:

1. Futures/Callables that don't use curly braces for the invoked method (e.g. a single-line method) won't get picked up
1. Statements with multiple method calls (e.g. var.method1().**method2()** or var.method2(**var.method2()**) will only have the first one followed.
1. Overloaded methods (public void method(String str) vs. public void method(String str, String str2) aren't supported. I haven't tested it, but I imagine it will simply take the last such declaration and throw out the others.
1. Methods called from inner classes on the outer class won't be understood (such as OuterClass.this.method()).
1. The tool assumes all ReentrantLock.tryLock() calls are successful (though you likely couldn't determine this with static analysis regardless).
1. The tool assumes that the code will not hold a ReadWriteLock's readLock() and writeLock() separately; that is, it will call lock.readLock().lock().