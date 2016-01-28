# BLINKY
## Java Source-code-line Instrumenter And Execution Tracer

Welcome to the Blinky wiki!

Blinky is a Source-code level instruction instrumenter and execution tracer for software systems that compile to Java Bytecode and target the Java Virtual Machine for execution.

**Source-code-line**: For the purposes of this project, a "source code line" or a "source code level instruction" is a single executable line of code, delimited by a newline character, within a Java source code file (*.java).

This instrumenter and execution tracer has the capability to log the execution of any source-code-instruction being executed during a software run. In addition, it also logs events that indicate the execution flow's entry and exit from a method. Event logs that indicate method exits take the form of return or throw instructions.

## ARCHITECTURE
*More to come.*

## EXTERNAL DEPENDENCIES

- ASM: Java Bytecode Manipulation And Ananlysis Framework (http://asm.ow2.org/index.html), v4.0
- LinLog Layout: (https://github.com/VijayKrishna/linloglayout) ... Run `git clone https://github.com/VijayKrishna/linloglayout.git && mvn compile && mvn install` to start using this as a dependency.
- Caryatid: (https://github.com/VijayKrishna/caryatid) ... Run `git clone https://github.com/VijayKrishna/caryatid.git && mvn compile && mvn install` to start using this as a dependency.

## INSTALLATION & USAGE INSTRUCTIONS

### Installation
The installation of Blinky is currently based on Maven.
To install, 

1. make sure that you have the latest installation of Maven (3.3.3) installed.  
2. Clone this git project and change into the project's
directory. 
3. Run `mvn compile` to do a sanity check. This should make sure that the 
project source is building properly. Any compilation issues will be best detected
here. 
4. There after run `mvn package` to generate the `.jar` file, which can then
be used as a java-agent in other test-running environments.

### Usage

#### Arguments to Blinky's Java Agent
`xile` ... profiler configuration, to control the kind of traces that are generated  
- `x` stands for method e**x**it events;
- `i` stands for method **i**nvocation events;
- `l` stands for source **l**ine execution events;
- `e` stands for method **e**nter events.

`whitelist` ... read a selection of classes, a.k.a. whitelist, to ensure that they are instrumented.

`0` ... no execution tracing.

Examples:

`xle,whitelist` will force the instrumenter to check against the whitelist, and trace method enter, exit and source line execution events.  
`l` will trace only source line execution events, while ignoring the whitelist.  
`i` will trace only method invocation events, while ignoring the whitelist.

#### Command line Example Usage
`java -Xbootclasspath/p:/path/to/asm-all-5.0.jar:/path/to/blinky-0.0.1-SNAPSHOT.jar -javaagent:/path/to/blinky-0.0.1-SNAPSHOT.jar=l,whitelist com.example.SystemUnderAnalysis`

#### Junit Support
In order to run your Junit test cases with Blinky's instrumentation, use Tacoco (http://github.com/spideruci/tacoco).
*More to come.*

### EXECUTION TRACES and .trc file format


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

The entry into a method's execution does not have a byte code instruction, and thus no real opcode. So, -2, -3, -5 are opcodes that i have made up identify various kinds of method entries.
* **-5** means that the execution has just **entered a constructor's execution**;
* **-3** means that the execution has just **entered a static method's execution**;
* **-2** means that the execution has just **entered a regular method's execution**;

**-1 on the other hand means "unknown line number"**. This will show up in "$enter$" or method-entry events, because the bytecode in any class file does not provide the source line number for a method's declaration ... Source Line number mapping in bytecode is available for only executable bytecode.

### Authors:
- Vijay Krishna Palepu, vpalepu [at] uci [dot] edu  
- James A. Jones, jajones [at] uci [dot] edu 

### Acknowledgements:
This work is supported by the National Science Foundation under awards `CAREER CCF-1350837` and `CCF-1116943`.

# LICENSE.txt

Refer to blinky/LICENSE.txt in this repository.