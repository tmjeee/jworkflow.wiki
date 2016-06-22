# Usage

## Flow#1: Sequential 
![](https://github.com/tmjeee/Workflow/blob/master/wiki/resources/flow%231.png)

```
  Input input = new Input.Builder().build();
  Workflow workflow =
            new WorkflowBuilder()
                .doTask("task1", (t)->{})
                .doTask("task2", (t)->{})
                .build();
 workflow.prettyPrintFlowDiagram();
```

```
  +-------+    
  |       | ->-----+
  |  0    |        |
  |       |        |
  +-------+        |
                   |
                   |
  +-------+        |
  |       | ->----/\----+
  |  1    |        |    |
  |       | -<-----+---\/
  +-------+             |
                        |
                        |
  +-------+             |
  |       | ->---------/\----+
  |  2    |             |    |
  |       | -<----------+---\/
  +-------+                  |
                             |
                             |
  +-------+                  |
  |       |                  |
  |  3    |                  |
  |       | -<---------------+
  +-------+    
               
               
Legend:
	0 - ___start___
	1 - task1
	2 - task2
	3 - ___end___
Conditions: 
```