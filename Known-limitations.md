This is a listing of the limitations I'm aware of in the system:

1. Comments with '{' or '}' in them will throw off the parser
2. Futures/Callables that don't use curly braces for the invoked method (e.g. a single-line method) won't get picked up