# Workers

## Block Workers
There are three **independent** different ways to prevent workers from working on your HITs:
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

The global block does not alter the reputation of the blocked worker, but still allows the workers to not only find and view your HITs but also to accept the HITs.
Shortly after a worker accepted a HIT he will get notified that he is blocked and is encouraged to return the accepted HIT. 

### Limit Block
This block allows you to specify a maximum number of assignments workers are allowed to process until they are getting blocked.

This block is disabled by default and can be enabled by setting the 'Number of Maximal Assignments Per Worker'-property in your project settings to a positive number. 
Additionally, you have to enable the 'Limit Block'-property in the project settings or during the batch creation. This means you are still able to perform batches without the limit block.

You can set the amount of processed assignments for every worker to an arbitrary number. For example, you can reduce the amount to re-enable a worker to work on your HITs.
To give a worker access to your assignments regardless of the limit set amount of processed assignments to -1.