The Log System for Triumph is one of the fundamental components.

LogConfig, which is used to config an output of a log.

The log configuration for the whole application. It has 6 dimensions,
    <br>Category
    <br>ObjectType
    <br>ObjectName
    <br>Tid(ThreadId)
    <br>Pid(ProcessId)
    <br>LogLevels(List of LogLevel)

For each log event, it will match the Category/Object Type/Object Name/Log Level to route it to different place.

The PID/TID will only be used to format the Log File Name Or Remote Url Format.

ShowRawLog: if it is true, the log will only output the message itself.