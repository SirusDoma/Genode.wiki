# Overview
The task classes represent the implementation of running logic that can be completed within a certain period of time or when certain conditions are met. The tasks can also be interrupted, reset, or made as if completed at any point in time.

`Gx::Task` has 4 states that represent the status of the task object:

- `Initial`: The task is in the initial state, indicating the instance has been created, or animation has been reset.
- `Running`: The task is currently running
- `Stopped`: The task is interrupted and no longer running; All internal states of the task are left as-is.
- `Completed`: The task is completed; All internal states of the task are at the expected terminal state.

## Starting a task
Like `Gx::Animation`, you must call `Update()` with the delta frame time in your game loop to start and run the task after creating the task instance. You don't have to check the task state before calling the `Update()` function because it will determine its state and only perform the logic when the task is in the appropriate state.

## Stopping a task
Call `Stop()` to stop a task. This will leave all internal states as-is. For example, if you have a task that is designed to fade the color opacity of a `Gx::Colorable` entity, stopping this task will let the opacity of the entity remain at the last value.

```cpp
// Create a fade tween that modifies "someEntity" opacity from its current opacity to 255 opacity within 5 seconds
Gx::Fade fade(someEntity, 255, sf::seconds(5.f));

// Update the tween every frame
fade.Update(delta);

// ... Stop the fade after running for some time. "someEntity" opacity will remain as it is
fade.Stop(); // opacity could be between 0 and 255 depending on when you stop the tween
```

## Resetting a task
Call `Reset()` to reset the task state to `Initial`, which effectively replays the task. After calling reset, all internal states of the task should be reset to the initial value.

```cpp
// Create a fade tween that modifies "someEntity" opacity from its current opacity to 255 opacity within 5 seconds
Gx::Fade fade(someEntity, 255, sf::seconds(5.f));

// Update the tween every frame
fade.Update(delta);

// ... Reset the fade after it is stopped or completed; you can also reset it when it is running. 
// "someEntity" opacity will be set to the value when the initial `Update()` is called
fade.Reset();
```

> [!important]
> The resetting of "internal states" will depend on the implementation details of `Gx::Task`. In other words, it will be your responsibility to define the initial state of the task and override the `Reset()` to reset the states according to your definition.  
> 
> For example, the tween classes in Genode will only capture the initial states of the target entity at the first `Update()` call and not in the constructor. This means if `someEntity` 's opacity is changed between the fade constructor and the initial fade update call, the "initial value" of the opacity will be the value when the initial update is called and not when the fade is constructed.
>
> Refer to the [Tween](#tween) section for further details.

## Completing a task
The tasks can be completed when the task conditions are met. However, you can force a task to mark itself as `Completed` by calling `Complete()` function. This will set the task's internal states into the expected terminal state.  

```cpp
// Create a fade tween that modifies "someEntity" opacity from its current opacity to 255 opacity within 5 seconds
Gx::Fade fade(someEntity, 255, sf::seconds(5.f));

// Update the tween every frame
fade.Update(delta);

// ... Complete the fade manually. 
// "someEntity" opacity will be set to 255
fade.Reset();
```

> [!important]
> Similar to `Reset()`, you will have to define the terminal state on your own and set all states into the terminal state by overriding the `Complete()` function.

# Built-in tasks
Genode provides built-in implementation tasks that you can use out of the box. These small tasks can be chained as building blocks to implement complex logic in your game.

## Action
`Gx::Action` is a task class that invokes the specified `std::function` upon activation. Once the task is started, it will invoke the function and mark itself as completed. This task is only useful when combined with other tasks.

```cpp
// Create an action that prints "hello world"
Gx::Action action([] ()
{
    std::cout << "hello world";
});

// Start and update the action every frame, the function will be invoked immediately on the first update call
action.Update(delta);
```

## Delay
`Gx::Delay` is a task that will do nothing for the specified time before marking itself as completed. This task is only useful when combined with other tasks.

```cpp
// Create a 5 seconds delay
Gx::Delay delay(sf::seconds(5.f));

// Start and update the delay every frame
delay.Update(delta);
```

## Scheduler
`Gx::Scheduler` is a task that will run for a specified amount of time and has a callback that will be called in between every certain interval that can be specified.

```cpp
// Create a scheduler object
Gx::Scheduler scheduler
(
    sf::seconds(60),                 // Scheduler will run for 60 seconds
    sf::seconds(10),                 // Scheduler update callback will be called every 10 seconds for 60 seconds
    [] (Scheduler& it, double delta) // The scheduler update callback, the delta time is the delta between this callback and previous update callback calls expressed in milliseconds
    {
        // Note that it is NOT guaranteed it will only be called 6 times (e.g. the callback is called when the task is marked as completed)
        std::cout << "hello from scheduler"; 
    }
);

// Alternatively, you can schedule a scheduler once, which give you something equivalent to combining Gx::Delay and Gx::Action
Gx::Scheduler scheduler = Gx::Scheduler::Once(sf::seconds(5.f), [] ()
{
    std::cout << "this callback will be called at least once after 5 seconds"
});

// Start and update the scheduler every frame
scheduler.Update(delta);
```

## Sequence
`Gx::Sequence` represents a collection of tasks that will be executed sequentially. This class can be used as a building block to chain multiple tasks and build complex logic.

```cpp
// Create the sequence
Gx::Sequence sequence = Gx::Sequence([] ()
    {
        // Callback when all tasks in the sequence has been completed
        std::cout << "completed all tasks!";
    },
    Gx::Delay(sf::seconds(5.f)),
    Gx::Action([]() { std::cout << "hello world"; })
);

// Start and update the sequence every frame
// This will print "hello world" and "completed all tasks!" after 5 seconds delay
sequence.Update(delta);
```

# Tween
Genode provides 4 built-in tween classes. These classes interact with the `Gx::Colorable` and the `Gx::Transformable` as the target entity.

## Fade
TBA

## Move
TBA

## Rotate
TBA

## Scale
TBA
