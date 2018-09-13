Tracing ("printing") debug information out from running software is pretty effective way to have a view to internals of the operations. The problem arises, when (1) you want to dump out some periodic data like FPS rates, time consumption of rendering pipeline phases and such, and (2) when you want to have a closer look to certain operations, without disabling traces from other parts of the software.

**Trace types:** There are two main types of traces:

1. Event logs: these are free format lines telling some events inside the software, like starting to load some scene and so on.
1. Periodic updates: these are values of some entities - real or generated - you want to track. The values are periodically updated. If you have used debuggers' watch window features, you know how they work.

**Trace grouping:** For both trace types, you also want to group related ones together. This helps you to examine certain issues closer, and separate the origins of the traces.

**Logger.py utility:** If we send all the different trace types and groups via one single communications like (e.g. printf() to stdout), the result is not anymore human readable. Important event logs are hidden inside vast amounts of periodic updates. What logger.py is meant for, is to "multiplex" the shared communications line (stdout) between several different origins of trace messages.

To do this, logger.py needs some basic identification information in the log line. This is how it works currently:

```
|                | Ungrouped   | Grouped
|Event log       | XXXXX       | :grpname> XXXXX
|Periodic update | @tag> XXXXX | @grpname:tag> XXXXX
```

Periodic updates are recognized by the '@' character at the start of the line. All periodic updates needs a "tag", a symbolic name for the value which is updated, e.g. "FPS". Both updates and event logs can have a group name. If logger does not recognize the type, it assumes it to be ungrouped event log.

- - -

**Few design principles:** Main design principle is that logger does not use any trace configuration data. Software starts outputting log lines, and logger reacts them accordingly. To make this working, there are few small things that needs to be taken care:

1. Game side logger needs to send at least one (even dummy) trace to "open" the group/tag at logger side. This needs to happen especially if the group/tag logging is disabled: if logger.py never receives an entry from disabled groups, it can't set up user interface to enable that group.

1. Logger.py settings architecture needs to be designed for this issue. Logger.py can never know, what groups & tag it receives next time from the game software it is running.
