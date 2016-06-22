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


## Flow#2: Decision
![](https://github.com/tmjeee/Workflow/blob/master/wiki/resources/flow%232.png)

```
   Input input = new Input.Builder().build();
   Workflow workflow =
            new WorkflowBuilder()
                .doTask("task1", (t)->{})
                .decide("decision1",
                    when("opt1").doTask("task2", (t)->{}),
                    when("opt2").doTask("task3", (t)->{})
                )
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
    ----                |
  /     \   ->---------/\-(0)+-(1)+
 /   2   \              |    |    |
 \       /  -<----------+---\/---\/
  \     /                    |    |
    ----                     |    |
                             |    |
  +-------+                  |    |
  |       | ->--------------/\---/\----+
  |  3    |                  |    |    |
  |       | -<---------------+---\/---\/
  +-------+                       |    |
                                  |    |
                                  |    |
  +-------+                       |    |
  |       | ->-------------------/\---/\----+
  |  4    |                       |    |    |
  |       | -<--------------------+---\/---\/
  +-------+                            |    |
                                       |    |
                                       |    |
  +-------+                            |    |
  |       |                            |    |
  |  5    |                            |    |
  |       | -<-------------------------+----+
  +-------+    
               
               
Legend:
	0 - ___start___
	1 - task1
	2 - decision1
	3 - task2
	4 - task3
	5 - ___end___
Conditions: 
	0 - "opt1"
	1 - "opt2"
```

## Flow#3: Decision & Loop
![](https://github.com/tmjeee/Workflow/blob/master/wiki/resources/flow%233.png)

```
 Input input = new Input.Builder().build();
 Workflow workflow =
      new WorkflowBuilder()
          .doTask("task1", (t)->{})
          .decide("decision1",
              when("opt1").doTask("task1", (t)->{}),
              when("opt2").doTask("task2", (t)->{}).doGoTo("task1")
          )
          .build();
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
  |       | -<-----+---\/-------------------+
  +-------+             |                   |
                        |                   |
                        |                   |
    ----                |                   |
  /     \   ->---------/\-(0)+-(1)+--------/\
 /   2   \              |    |    |         |
 \       /  -<----------+---\/---\/--------\/
  \     /                    |    |         |
    ----                     |    |         |
                             |    |         |
  +-------+                  |    |         |
  |       | ->--------------/\---/\----+---/\
  |  3    |                  |    |    |    |
  |       | -<---------------+---\/---\/---\/
  +-------+                       |    |    |
                                  |    |    |
                                  |    |    |
  +-------+                       |    |    |
  |       | ->-------------------/\---/\----+
  |  4    |                       |    |
  |       | -<--------------------+---\/
  +-------+                            |
                                       |
                                       |
  +-------+                            |
  |       |                            |
  |  5    |                            |
  |       | -<-------------------------+
  +-------+    
               
               
Legend:
	0 - ___start___
	1 - task1
	2 - decision1
	3 - task2
	4 - task3
	5 - ___end___
Conditions: 
	0 - "opt1"
	1 - "opt2"
```