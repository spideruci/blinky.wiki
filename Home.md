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
4. There after run `mvn compile && mvn test && mvn package && mvn assembly:single` to generate the `blinky-0.0.1-SNAPSHOT-jar-with-dependencies.jar` file (under the `target` directory), which can then be used as a java-agent to instrument and profile executions of software programs that are run with the `java` command.

### Usage

The following is a basic structure of using `blinky` as a java-agent with the `java` command, to instrument and profile a system-under-analysis:
`java -Xbootclasspath/p:/path/to/blinky-0.0.1-SNAPSHOT-jar-with-dependencies.jar -javaagent:/path/to/blinky-0.0.1-SNAPSHOT-jar-with-dependencies.jar=<arguments-to-blinky-java-agent> com.example.SystemUnderAnalysis`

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

#### Junit Support
In order to run your Junit test cases with Blinky's instrumentation, use Tacoco (http://github.com/spideruci/tacoco).
*More to come.*

### [EXECUTION TRACES (.trc) File Format](https://github.com/spideruci/blinky/wiki/EXECUTION-TRACES-(.trc)-File-Format)


### Authors:
- Vijay Krishna Palepu, vpalepu [at] uci [dot] edu  
- James A. Jones, jajones [at] uci [dot] edu 

### Acknowledgements:
This work is supported by the National Science Foundation under awards `CAREER CCF-1350837` and `CCF-1116943`.

# LICENSE.txt

Refer to blinky/LICENSE.txt in this repository.