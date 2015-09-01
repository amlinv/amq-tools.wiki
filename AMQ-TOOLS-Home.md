# Overview
This is currently the main site for the AMQ TOOLs package, a set of command-line utilities for performing basic JMS operations with ActiveMQ, such as consuming messages and producing messages.  It was developed out of a need for simple command-line tools for interacting with ActiveMQ.

# Installation
Here's how I install the tools; note the prerequisites of ~/lib and ~/bin directories.
* Download the sources (git clone https://github.com/amlinv/amq-tools)
* Build (mvn package)
* Install the library (cp target/amq-tools-1.0.0-jar-with-dependencies.jar ~/lib)
* Install and update the shell script (cp src/main/scripts/bin/amq-tool ~/bin)
* Adjust the version and path to the jar file in the amq-tool script

# Running the Tools
General syntax for running any tool:

amq-tool \<tool-name\> \<amq-url\> \<destination-name\>

See the documentation for individual tools for more information.

# Current Tools
Here is the list of tools currently implemented:
* DestroyDestination - remove a destination from the broker.
* DumpMessageFile - dump the contents of a message file.
* FloodConnections - create large numbers of connections.
* ProgrammableTool
* QueueConsumer - consume messages from a Queue and display on standard output.
* QueueProducer - produce messages to a Queue; each line of input generates a single message.
* TopicProducer - produce messages to a Topic; each line of input generates a single message.
* TopicSubscriber - subscribe to messages from a Topic and display on standard output.
* TransactionFailureProcessor


# Example command-lines
`amq-tool ProgrammableTool consume queue tcp://localhost:61616 abc`

`amq-tool ProgrammableTool produce queue tcp://localhost:61616 abc`

`amq-tool ProgrammableTool produce queue tcp://localhost:61616 abc -HCorrelationID=123`

`amq-tool QueueProducer tcp://localhost:61616 abc`

`seq 1 100 | amq-tool ProgrammableTool produce queue tcp://localhost:61616 oneHundred`

`amq-tool ProgrammableTool consume queue ofile tcp://localhost:61616 abc`

`amq-tool ProgrammableTool produce queue ofile tcp://localhost:61616 abc`
