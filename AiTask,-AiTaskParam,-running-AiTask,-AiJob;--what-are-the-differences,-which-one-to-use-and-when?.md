## There are number of ways to make your AI do stuff using ai graphs, here we discuss what each one does, and when to use them.

**AiTask** - base class for all tasks of your AI. It's essentialy class that execute some code.

**AiTaskParam** - it differs from basic task in that it have generic type, and operates on array of objects of that type. 
It have GetBest method that evaluates array of parameters you have to provide using ScorerParams, which are also generic type. Those scorers must have matching type for AiTaskParam generic type, and that way you can use different scorers to differently score each element of mentioned array of parameters.

**Running AiTask** - this is not actual type, every AiTask can be running task by returning true in overriden IsRunningTask property.
Running task differs from basic task in that basic task don't stop execution of graph in any way and is executed immediately, just like normal C# method;
while running task allows for writing code that will execute across many frames, and will stop execution of graph until it is finished - this is also important difference between AiJob and running AiTask - AiJob doesn't stop execution of graph.
AiTaskParams can also be running task.

**AiJob** - You can think of it as running task, but one that does not block execution of graph, it will just start and run for some time, while graph will immediately continue further execution. If task execution will overlap(ai job still running when graph will try to start it) it will be ignored.

## Use cases
**AiTask** can be treated as normal C# method call, you will use it for simple actions like setting some value, changing ai state etc.

**AiTaskParams** is most commonly useful for movement - it will score many positions and move to highest scored ones, generally selecting 'best' parameters of out many and doing some action related to it.

**Running AiTask** is very useful is two cases: when you want ai to do something that cannot be interrupted by other ai stuff and you know it takes some time to do, for example playing some animation that shouldn't be interrupted by any other ai action. Second case is load balancing(spreading across multiple frames) heavier AiTasks, like scanning many positions using Physx queries.

**AiJob** can be used as something to do something in 'background' or some action that take some time but does not interfere with any other actions your ai may do. It can also be used as kind of 'state' for ai - for example fleeing behaviour, considering that SmartAi graphs are by design stateless and always evaluated from the beginning, doing this by AiJob makes doing such behaviour much easier and convenient, because we don't have to use any global variables like GraphVariables or implement them on context to store state or in global context meaningless variables like fleeing time.