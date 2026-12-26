# Core Specific Operation

## 1. Responsibilities

This module's primary responsibility is to coordinate the game systems through `GameManager`, `EventBus` and `SequenceManager`.

## 2. GameManager: System Lifecycle Manager

This object is responsible for initializing, coordinating the updates of, and shutting down the systems belonging to the current `GameSession`.

### Interface and Interaction with Application

Upon request from `Application`, `GameManager` initializes the systems required for the current `GameSession`, respecting their dependencies.

If a system fails to initialize, the initialization process is immediately interrupted. All previously initialized systems are then shut down in reverse initialization order (rollback). Once the rollback is complete, `GameManager` reports the failure to `Application`.

During the session, `Application` delegates update requests to `GameManager`, which coordinates the updates of the initialized systems. The update phases and their execution order are defined in `GameSpecification.md`. `GameManager` must ensure that systems are updated according to these phases and the current simulation state.

When the player requests to quit the game, `Application` asks `GameManager` to shut down the session's systems in the appropriate order.

The shutdown procedure consists of the following steps:

1. All currently executing sequences are cancelled. The `SequenceManager` must wait until their cancellation and recovery procedures have been completed.
2. All remaining `EventBus` subscriptions are removed through `cancel_all_subscriptions()`.
3. The `SequenceManager` executes the predefined `shutdown_session` sequence, which is responsible for stopping the session's systems in the appropriate order.
4. Once the shutdown sequence has completed, the `SequenceManager` closes itself and reports the shutdown result to `GameManager`.

Once the shutdown procedure is complete, `GameManager` notifies `Application`, which can then safely destroy the `GameSession` and release its associated resources.

## 3. EventBus: Event-Based Communication

The `EventBus` is responsible for enabling decoupled communication between game systems through events. It allows a system to subscribe a method to a specific event type so that the method is automatically invoked whenever an event of that type is emitted.

### Subscription and Event Dispatching

A system can subscribe a method to a specific event type through the `EventBus`. When an event is emitted, the `EventBus` synchronously executes all valid callbacks subscribed to that event type. All callbacks must have completed execution before the emission operation returns.

Each callback is executed at most once per event emission. Duplicate subscriptions of the same callback to the same event type are not allowed. However, a callback may subscribe to different event types.

The execution order of callbacks is not guaranteed. Systems must therefore not rely on the order in which callbacks are executed or use the `EventBus` to enforce execution dependencies.

Changes to subscriptions made during event dispatching are deferred until the current dispatch operation has completed. The EventBus uses a snapshot of the subscriptions available at the beginning of each dispatch operation. Consequently, new subscriptions and unsubscriptions only take effect during subsequent event emissions. All callbacks included in the initial snapshot must therefore be executed, even if their subscriptions are removed during dispatching.

### Exception Handling

Callbacks are independent of one another. If a callback raises an exception during event dispatching, the `EventBus` must isolate the failure and continue executing the remaining callbacks.

Exceptions must be reported or logged so that callback failures can be diagnosed without interrupting event dispatching.

### Subscription Lifecycle Management

Subscriptions are automatically removed when their associated subscriber objects are destroyed. The `EventBus` must not keep subscriber objects alive solely because they have active subscriptions.

A system can also explicitly unsubscribe a method when it no longer needs to receive a particular event type.

### EventBus Cleanup

When the `EventBus` is no longer needed, all remaining subscriptions must be removed through `cancel_all_subscriptions()`. This ensures that no obsolete callbacks remain registered when the current game session ends.

## 4. SequenceManager: Command Sequence Orchestrator

The `SequenceManager` is responsible for defining, validating, executing and monitoring sequences of commands involving multiple game systems.

It provides a common execution mechanism for elementary and composite commands, allowing game systems to coordinate complex operations without directly managing their execution order.

A sequence can only be requested by authorized game systems through the internal SequenceManager interface. No player-facing interface or external game data may directly request the execution of arbitrary commands or sequences.

### Command Registry

Elementary commands are implemented as Python classes and registered in a central command registry.

Each command must define its expected parameters, the exclusivity categories it requires, and the operations needed for its execution, progress monitoring, cancellation and, when applicable, compensation.

The registry provides the `SequenceManager` with access to the available commands and their specifications.

### Sequence and Composite Command Definitions

Sequences and composite commands are defined in JSON files.

A sequence consists of an ordered list of commands to be executed. Each command is identified by its registered name and may receive parameters.

Composite commands group several existing commands into a reusable sequence of operations. They follow the same execution contract as elementary commands and can be used within other sequences or composite commands.

Composite commands and sequences must be validated before execution. This validation includes checking their structure, command references, parameters and dependencies. Circular references between composite commands are not allowed.

### Sequence Execution

Game systems can request the execution of a sequence through the `SequenceManager`, providing its identifier and any required parameters.

The `SequenceManager` executes the commands in the order defined by the sequence. A command must complete successfully before the next command can begin.

Commands may either complete immediately or require multiple updates before their execution is finished. The `SequenceManager` monitors their progress and determines when to proceed to the next command.

Command execution results follow a return-code convention:

- `None` indicates that the command is still running.
- `0` indicates successful completion.
- Any non-zero integer indicates that the command has failed.

When a command fails, the current sequence is immediately interrupted and its recovery procedure is initiated.

Multiple independent sequences may execute simultaneously. Their execution states must remain independent of one another.

### Command Exclusivity

Commands may belong to one or more exclusivity categories. These categories define which commands cannot execute simultaneously because they require exclusive access to shared resources or systems.

A command can only start when all its required categories are available. The `SequenceManager` must acquire all required categories atomically before allowing the command to execute.

If one or more required categories are already occupied, the command must wait until all of them become available.

The categories remain reserved for the duration of the command's execution and are released once it completes, fails or has finished handling a cancellation request.

Consequently, commands requiring disjoint categories may execute simultaneously, while commands sharing at least one category must execute sequentially.

### Cancellation and Compensation

An executing sequence can be explicitly cancelled.

When a sequence is interrupted, either through cancellation or a command failure, the `SequenceManager` initiates a recovery procedure:

1. The currently executing command receives a cancellation request and must handle its termination appropriately.
2. Previously completed commands that provide compensation operations are compensated in reverse execution order.
3. Once the recovery procedure is complete, the sequence is marked as either failed or cancelled, depending on the reason for its interruption.

Commands are not required to provide compensation operations when their effects cannot or do not need to be reversed.

### Error Handling and Recovery

A compensation operation must report its own execution result.

If a compensation operation fails, the `SequenceManager` must record and report the failure but continue attempting the remaining compensations.

The recovery procedure must therefore not be interrupted by an individual compensation failure.

The final recovery result must distinguish between successful restoration and partial restoration. Relevant error information, including failed commands and compensation operations, must be made available to the system responsible for handling the situation.

The `SequenceManager` is responsible for reporting execution and recovery results, but does not determine the appropriate application-level recovery strategy. Decisions such as maintaining the session, returning to the main menu or terminating the current session remain the responsibility of the relevant application-level components.

### Shutdown Management

The `SequenceManager` is responsible for coordinating the shutdown of session systems through a predefined `shutdown_session` sequence.

This sequence is defined in JSON and must stop the systems in an order consistent with their dependencies.

Unlike ordinary sequences, a failure during shutdown must not interrupt the execution of the remaining shutdown commands. The `SequenceManager` must record and report individual failures while continuing the shutdown procedure whenever possible.

Shutdown commands are not required to provide compensation operations, as their effects are generally not intended to be reversed.

The `SequenceManager` must remain operational until the shutdown sequence has completed. It then closes itself and makes the overall shutdown result available to `GameManager`.

## 5. Observability and Diagnostics

The `EventBus` and `SequenceManager` must provide sufficient diagnostic information to make their execution traceable and facilitate the identification of errors.

Diagnostic information must allow developers to understand what happened during an event dispatch or sequence execution, identify the components involved and determine the cause of any failure.

### EventBus Diagnostics

The `EventBus` must make diagnostic information available for event dispatching, including:

- The type of event emitted.
- The callbacks invoked in response to the event.
- Any exceptions raised during callback execution.

This information must make it possible to identify callbacks that failed without preventing the execution of other callbacks.

### SequenceManager Diagnostics

The `SequenceManager` must maintain diagnostic information for each sequence execution, including:

- The identifier of the executed sequence.
- The commands executed and their respective execution results.
- The exclusivity categories acquired by each command.
- The command responsible for any execution failure.
- The cancellation and compensation operations performed.
- Any errors encountered during execution or recovery.

This information must make it possible to reconstruct the execution history of a sequence and identify failures, including those occurring during recovery.

### Diagnostic Reporting

Errors and exceptional situations must be reported with sufficient context to facilitate their diagnosis. When available, the original exception and relevant error details must be preserved rather than replaced by generic failure information.

Diagnostic information must remain accessible to the relevant components responsible for handling errors and must be suitable for logging.
