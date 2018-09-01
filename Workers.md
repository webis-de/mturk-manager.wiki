# Workers

## Block Workers
There are three different ways to prevent workers from working on your HITs:
1. [Global Block](#global-block)
2. [Project Block](#project-block)
3. [Limit Block](#limit-block)

### Global Block
This block uses the built-in block feature from MTurk and therefore **blocks the worker for everybody using the same MTurk account.**
This block forbids workers to search and view your HITs and should only be used for workers performing badly all the time.
This block should be used with caution since it downgrades the reputation of the blocked worker.

### Project Block
Similar to the global block, the project block prevents workers to work on your HITs.
But this block works only project-wide and therefore allows blocked workers to work on other projects even within the same MTurk account.   
The global block does not alter the reputation of the blocked worker, but still allows the workers to not only  find and view your HITs but also to accept the HITs.
Shortly after a worker accepted a HIT he will get notified that he is blocked and is encouraged to return the accepted HIT. 

### Limit Block