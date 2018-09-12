Tracing ("printing") debug information out from running software is pretty effective way to have a view to internals of the operations. The problem arises, when (1) you want to dump out some periodic data like FPS rates, load times and such, and (2) when you want to have a closer look to certain operations, without disabling traces from other parts of the software.

There is two larger trace groups: (1) log messages, and (2) periodic "watch" values. Log messages are in principle one-time notifications that software did something. Periodic values are similar to watch window values in debuggers - you want to have frequent update of the certain values to see how things go on. But when you dump periodic refreshes, it at the same time makes it very hard to read the other log lines.

**Logger** (engine/build/logger.py) is a tool for organizing this log/trace data. It executes the software, and grabs the standard io to pipes. When software is running, it reads the stdout (and stderr), and parses the trace data. Logged lines are attached with special format, to give logger information where they should go:

`:group> XXXXX` - this is a log line belonging to specified group.

`@tag> XXXX` - this is updated value to "tag"

`@group:tag> XXXX` - tags can be in different groups.

If logger does not detect these formats, it assumes that the line is regular "non-grouped" log event.

Some actual examples from traces:

...

- - -

**Few design principles** Main design principle is that logger does not use any trace configuration data. Software starts outputting log lines, and logger reacts them accordingly.

- - -

Logger.py processes traces and organizes them to GUI for examining. The related part is engine/util/logger.d, which contains game-side implementation to log out lines for logger.py.
