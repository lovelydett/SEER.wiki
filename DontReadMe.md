Welcome to the Gogo wiki!

## GogoRT
GogoRT is supposed to provide a single-process runtime for autonomous driving tasks with Quick Reactive Mechanism. It basically consists of following key components:

1. Task.   
A task describes a specific code path of processing designated input (s) and publishes output (s)

2. Message.  
A specific type of message is a specific class with bundled data fields.

3. Communication buffer.  
This buffer is supposed to be a singleton tool to support message channels between routines. The communication buffer is also on duty of triggering the ready down-stream routines.

4. Routine.  
A routine wraps the task instance (a bound function that could be executed immediately) and other metas (e.g., priority, CPU affinity).

5. Worker (Thread) Pool. 
A worker is essentially an active thread with a specific core affinity and priority to be ready to bound with a routine 

6. Scheduler.  
The scheduler is actually a singleton keeps the state of run-time routines and workers, whenever a new routine is created or a running routine finishes, the scheduler matches the latest available routines onto free workers

The detailed component design and implementation is TBC.

## P/S Mechanism
Note that what GogoRT support is not a typical data distribution service (DDS) since its single-process nature, therefore no IPC techniques (e.g., serialization, IPC) is involved. The P/S between routines are actually inter-threads or process-local


## Inference Framework
Just do infer


## Algorithms
1. Point cloud segmentation & recognition
2. Image segmentation & recognition
3. Lane detection
4. Traffic light detection
5. Transformation
6. Prediction
7. Planning
8. Control