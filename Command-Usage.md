# DestroyDestination

`DestroyDestination <broker-url> <destination-name> ...`

## Examples

`DestroyDestination tcp://localhost:61616 queue://abc topic://def`


# DumpMessageFile

`DumpMessageFile [filename]`


# FloodConnections

`FloodConnections <broker-url> <connection-count>`

# ProgrammableTool

`ProgrammableTool [options] {consume | produce} <broker-url> <destination-name>`

## Options

* `-D<property>=<value>`
* `-f<message-filename>`
* `-H<header-name>=<value>`
* `ofile`
* `{ queue | topic }`

## Examples

`ProgrammableTool consume tcp://localhost:61616 queue abc`  
`ProgrammableTool consume topic tcp://localhost:61616 queue abc`  
`ProgrammableTool consume -fmsg.dat ofile tcp://localhost:61616 queue ActiveMQ.DLQ`


# QueueConsumer

`QueueConsumer <broker-url> <queue-name>`

## Examples

`QueueConsumer tcp://localhost:61616 abc`


# QueueProducer

`QueueProducer <broker-url> <queue-name> ["hdr":<header-name>=<value> ...]`


## Examples

`QueueProducer tcp://localhost:61616 abc`  
`QueueProducer tcp://localhost:61616 abc hdr:started="$(date)"`


# TopicProducer

`TopicProducer <broker-url> <topic-name>`


## Examples

`TopicProducer tcp://localhost:61616 def`


# TopicSubscriber

`TopicSubscriber <broker-url> <topic-name> ["timeout"=<timeout>]`


## Examples

`TopicSubscriber tcp://localhost:61616 def`  
`TopicSubscriber tcp://localhost:61616 def timeout=1000`


# TransactionFailureProcessor

`TransactionFailureProcessor <broker-url> <queue-name>`
