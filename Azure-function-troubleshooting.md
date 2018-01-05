# Function just dies and no log

Example code:
```clojure
(defn fail-hard
  [req]
  (go
    (throw (js/Error. "Fail hard! Hedge does not catch this? And AWS/Azure does not handle this properly"))
    "Fake return value which should be handled by hedge."))
```
Neither Hedge nor Azure itself does not log properly uncaught exception. Basic function log and application insight does not reveal usable information about function crash or if lucky(xxx % change) exception is logged. This kind of crash is easy to code accidentally if using go blocks without proper try-catch blocks. Some type of errors are logged while other type of error are never logged.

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
which does not really help finding coding errors.

## function logs
Function logs are stored in `D:\home\LogFiles\Application\Functions\Function` directory but those logs contain same lines which are shown in Function Logs 

## THE LOG