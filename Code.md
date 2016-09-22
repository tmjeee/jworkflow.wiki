## Build Workflow using WorkflowBuilder 
```
  Workflow workflow = 
     new WorkflowBuilder()
        ....
        .build();
```


## Create Workflow Task
```
  Workflow workflow = 
     new WorkflowBuilder()
         .doTask("nameOfTask", 
            (input) -> {
                // do stuff when this workflow step is entered
            })
         .build();
```


## Create Workflow Decision
```
 import static com.tmjee.evo.workflow.WorkflowBuilder.when;

 Workflow workflow =
    new WorkflowBuilder()
        .decide("task1",
            when("option1").doTask("task2", (input)->{
                 // do stuff when option1 is provided    
            }),   
            when("option2").doTask("task3", (input)->{
                // do stuff when option2 is provided
            }),
            otherwise().doTask("task4", (input)->{
                // do stuff when neither option1 or option2 is provided
            })
        )
        .build(); 
```

## Workflow with nested decision/tasks
```
  Workflow workflow =
            new WorkflowBuilder()
                .doTask("task1", (t)->{})
                .decide("decision1",
                    when("opt1").doTask("task2", (t)->{}),
                    when("opt2")
                        .doTask("task3", (t)->{})
                        .doTask("task4", (t)->{})
                        .doTask("task5", (t)->{})
                        .doGoTo("task1")
                )
                .build();
```


## Print workflow in console
```
 wokflow.prettyPrintFlowDiagram();
```



## Save workflow
```

```


## Load Workflow
```

```

## Query workflow
```
Input input = new Input.Builder();
Workflow workflow = ...

if (workflow.hasNextStep()) {
   input.setResult(...); 
   WorkflowStep step = workflow.next(input);
   
   ...
}


```
