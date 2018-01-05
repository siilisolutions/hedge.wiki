# Function just dies and no log

## The problem
Function just dies without logging any sane information. How can I debug this? What did I do wrong?

Example code:
```clojure
(defn fail-hard
  [req]
  (go
    (throw (js/Error. "Fail hard! Hedge does not catch this? And AWS/Azure does not handle this properly"))
    "Fake return value which should be handled by hedge."))
```

This example code simulates common error: uncaught exception in js events. Normally uncaught event go directly to node runtime, node closes itself and prints stack of the exception to stderr. In Azure environment things are more complicated because stdout and stderr are not logged and user should write logs with context.log object.

One workaround for this problem is to catch uncaught exceptions with `uncaughtException` event, log to stack and rethow exception to kill node process. Sadly this solution did not work with Azure because TBD(bug in azure, coding error in function code, something else?).  ref: [Node documentation](https://nodejs.org/api/process.html#process_event_uncaughtexception)

Neither Hedge nor Azure itself does not always log properly uncaught exceptions. Basic function log and application insight do not always reveal usable information about function crash. This kind of crashes are easy to code accidentally if using go blocks without proper try-catch blocks. Some type of errors are logged while other type of error are never logged.

If functions die you should check in function app runtime environment. Function app runtime create log(s) in `D:\home\LogFiles\`

## eventlog.xml
´eventlog.xml´ contain following event for example code:
```
    <Event>
        <System>
            <Provider Name=".NET Runtime"/>
            <EventID>1026</EventID>
            <Level>1</Level>
            <Task>0</Task>
            <Keywords>Keywords</Keywords>
            <TimeCreated SystemTime="2018-01-05T08:58:37Z"/>
            <EventRecordID>23265468</EventRecordID>
            <Channel>Application</Channel>
            <Computer>RD0003FFA477BA</Computer>
            <Security/>
        </System>
        <EventData>
            <Data>Application: w3wp.exe
Framework Version: v4.0.30319
Description: The process was terminated due to an unhandled exception.
Exception Info: System.AccessViolationException
   at EdgeJs.Edge.NodeStartx86(Int32, System.String[])
   at EdgeJs.Edge+&lt;&gt;c__DisplayClass2.&lt;Func&gt;b__1()
   at System.Threading.ThreadHelper.ThreadStart_Context(System.Object)
   at System.Threading.ExecutionContext.RunInternal(System.Threading.ExecutionContext, System.Threading.ContextCallback, System.Object, Boolean)
   at System.Threading.ExecutionContext.Run(System.Threading.ExecutionContext, System.Threading.ContextCallback, System.Object, Boolean)
   at System.Threading.ExecutionContext.Run(System.Threading.ExecutionContext, System.Threading.ContextCallback, System.Object)
   at System.Threading.ThreadHelper.ThreadStart()

            </Data>
        </EventData>
    </Event>
```
which does not really help finding coding errors but might be helpful if function apps do not start properly.

## function logs
Function logs are stored in directories inside `D:\home\LogFiles\Application\Functions\Function` but those logs contain same lines which are shown in Function Logs window.

## Function app host log
Best information about function crashes might be found on host logs in `D:\home\LogFiles\Application\Functions\Host` directory. 

Example:
```
2018-01-05T09:30:47.386 Error: Fail hard! Hedge does not catch this? And AWS/Azure does not handle this properly
    at Error (native)
    at D:\home\site\wwwroot\fail-hard\index.js:2439:12
    at d (D:\home\site\wwwroot\fail-hard\index.js:2437:342)
    at b (D:\home\site\wwwroot\fail-hard\index.js:2438:350)
    at cljs.core.async.impl.ioc_helpers.run_state_machine (D:\home\site\wwwroot\fail-hard\index.js:2106:259)
    at cljs.core.async.impl.ioc_helpers.run_state_machine_wrapped (D:\home\site\wwwroot\fail-hard\index.js:2107:134)
    at D:\home\site\wwwroot\fail-hard\index.js:2439:243
    at Immediate.cljs.core.async.impl.dispatch.process_messages (D:\home\site\wwwroot\fail-hard\index.js:2064:232)
    at runCallback (timers.js:672:20)
    at tryOnImmediate (timers.js:645:5).
```

This shows that node runtime got uncaught exception from go block. Locating correct go block might be hard task because code is mangled but this is still better than no log. It is still unknown and undocumented when host logs are created and why. 

PROBLEMS: It is possible to do multiple function invocations without host logs being updated. 

[Kudu console](https://github.com/projectkudu/kudu/wiki/Kudu-console) or [Azure Storage Explorer](https://azure.microsoft.com/en-us/features/storage-explorer/) can be used to open files but most flexible way would be a command which downloads and shows latest log. 