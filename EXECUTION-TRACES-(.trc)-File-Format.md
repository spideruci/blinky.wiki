**THIS FORMAT IS UNDERGOING MAJOR CHANGES. FOR FURTHER INFORMATION PLEASE CONTACT vpalepu [at] uci [dot] edu **

Execution Traces, for software program runs, are stored in trace files or *.trc files. These traces have been tailored for Java programs.
Each line in a trace file (.trc) represents the execution of a Java source code instruction and it has the following format:

    *<thread-id>*<log-id>,<time>,<object-instance-code>,<source-code-line-number>,<owner-class-name>,<owner-method-name>,<log-family>,<opcode>

`<thread-id>` is obtained from the following code snippet: `Thread.currentThread().getId()`. It identifies the thread of execution along which the source code instruction was executed. NanoXML is a single threaded applicaiton; thus you should see only one thread id.

`<log-id>` is a unique id assigned to the log of an event execution.

`<time>` is the time it took for the execution to reach and log the event.

`<owner-class>` is the name of the class that contains the source code instruction.

`<owner-method>` is the name and the type-descriptor of the method that contains the source code instruction.

`<source-code-line-number>` is the actual line number (within a Java source file) of the executed source code instruction.

`<opcode>` is meaningfully stored in the event of recording execution logs for `return` or `athrow` statements. The opcode in the case of `return` is useful to decipher the kind of value being returned (e.g. int, float, double, long, object/array reference, etc.).

`<object-instance-code>` is the dynamically observed system-hashcode for the `this` object *iff* the `owner-method` is an instance member of the `owner-class`. This value is computed with the `System.identityHashcode(Object object);` method available in the Java SDK, and may not be the same as the `hashcode()` method available to all objects in Java. In the event of a static `owner-method` the name of the `owner-class` is recorded instead of a numeric hashcode value.

`<log-family>` indicates the type of event logged in the execution trace and can either be an `$enter$`, `$return$`, `$athrow$` or `$sourcelinenumber$`.

#### Negative numbers and their meaning

##### Used as opcodes
The entry into a method's execution does not have a byte code instruction, and thus no real opcode. So, -2, -3, -5 are opcodes that i have made up identify various kinds of method entries.
* **-5** means that the execution has just **entered a constructor's execution**;
* **-3** means that the execution has just **entered a static method's execution**;
* **-2** means that the execution has just **entered a regular method's execution**;

**-1**, when used as an opcode is used to indicate source code lines.

##### Used as 'unknown' source line number
**-1 on the other hand means "unknown line number"**. This will show up in "$enter$" or method-entry events, because the bytecode in any class file does not provide the source line number for a method's declaration ... Source Line number mapping in bytecode is available for only executable bytecode.