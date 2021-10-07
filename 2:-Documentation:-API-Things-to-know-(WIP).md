Please check out [the example repo first](https://github.com/gaucho-matrero/altoclef-example) which shows how to create custom commands + tasks.

## Running a task
```java
AltoClef altoClef = ...gotten from somewhere...;
altoClef.runUserTask(task, onTaskFinish);
```

## Making a Task

1) Extend `Task.
2) Define the `isEqual` method. When creating a new task that returns true with `isEqual` to the currently running task, the new task will be discarded and the currently running task will keep going.
3) Initialize stuff in `onStart` (often this may be left empty)
4) Stuff that happens each frame gets put in `onTick`. Return other tasks to run sub-tasks (most of the work happens here)
5) Clean up/clear stuff in `onStop` (if `onStart` is empty, this is also empty.)

## BotBehaviour (formerly ConfigState)

Use this when running a task. Each task has its own "stack frame" of behavior, and this must be enforced as such.

Example:
```java
@Override
protected void onStart(AltoClef altoClef) {
    altoClef.getBehaviour().push();
    altoClef.getBehaviour().addProtectedItems(Items.COBBLESTONE); // Do not throw out cobblestone/use for bridging while this task runs.
}
@Override
protected void onStart(AltoClef altoClef) {
    altoClef.getBehaviour().push();
}
```

**ALWAYS pair a push with a pop! Otherwise the entire system may break/bug out**


## TaskCatalogue

Use `TaskCatalogue` to get items in your commands.

Examples:
```java
return TaskCatalogue.getItemTask(Items.COBBLESTONE, 4);
return TaskCatalogue.getItemTask("planks", 4); // Gets any kind of plank
```

## InventoryTracker

Checks if we have items in our inventory.

Examples:
```java
if (!altoClef.getInventoryTracker().hasItem(Items.CLOCK)) {
    return TaskCatalogue.getItemTask(Items.CLOCK, 1);
}
int numberOfSticks = altoClef.getInventoryTracker().getItemCount(Items.STICKS);
int numberOfFlowers = altoClef.getInventoryTracker().getItemCount(ItemHelper.FLOWER);
```

## EntityTracker

TODO

## BlockTracker

TODO

## SimpleChunkTracker (and it's only use)

TODO

## ContainerTracker (only really for checking cached chests)

TODO