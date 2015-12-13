# workqueue

The main purpose of _workqueue_ is to keep track of complete and incomplete tasks and distribute tasks to compute cycles for completion. 

### klipreduce_wq

This script arranges tasks into different logs based on completion or failure to complete. After arranging the tasks, the program dispatches tasks that need to be completed. Should tasks fail, they will be sent to the failed task log; if they succeed, they are sent to the completed task log. Tasks can be resumed.

### makeFlowMaker

This script creates a MakeFlow script based on a dictionary of light and dark images.

### work_queue_example

This script serves as an example on how to use workqueue.

### wq_multiq_test

This script is a test that assigns tasks to workers selectively.

### wq_test

This script is another test that gets workers working.
