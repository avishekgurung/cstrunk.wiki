# Intro
Redis is an open source, advanced key-value store and a serious solution for building high-performance, scalable web applications.

# Installation and Check
Installation can be done by following any tutorial in the net.

**To start a server:** 

Run 'redis-server' in the installed directory.
Eg ./redis-3.0.3/src/redis-server 

**Running the client**

We can open n number of command prompt and run the command **'redis-cli'**. To make sure that redis is running properly, login to the client and type 'PING', you will get the reply as 'PONG'. Also, you can set key value pair. 
Eg,
```
SET person 'Avishek Gurung'
GET person --> gives 'Avishek Gurung'
```

# Pub/Sub in redis
The publish and subscribe message paradigm in redis is implemented by **PUBLISH**, **SUBSCRIBE** and **UNSUBSCRIBE**. The significance of pub/sub paradigm is that the publishers(senders) are not programmed to send a message to a particular receiver. Rather the sent messages are classified into 'channels'(categories). And anyone who shows interest into the channel will receive the messages. This decoupling of publishers and subscribers (senders and receivers) gives greater scalability and better network topology.

So this is the main significance of pub/sub. The sender and the receiver are not known to one another and they work independent of one another.

## SUBSCRIBE

Syntax:
```
SUBSCRIBE channel1 channel2 ...
```
Anyone who subscribes to these channel will receive the message when the sender sends a message to this channel.

## PUBLISH
Syntax:
```
PUBLISH channel_name "Message"
```
Example:
* 1. Open one terminal and type 'redis-cli'
* 2. SUBSCRIBE names
* 3. Open another terminal and type 'redis-cli'
* 4. PUBLISH names 'Avishek Gurung'
When the above step is performed, the 1st terminal receives a message.

# DATA STRUCTURES in REDIS
## LIST
List is one of the data type in Redis. List is simply a lists of strings which are sorted by insertion order. We can add elements to the beginning(left) of the List or to the end(right) of the List. 

Inserting elements into the list say "org".
```
LPUSH org "google"
LPUSH org "amazon"
LPUSH org "microsoft"
```
```
LRANGE org 0 -1 gives
```
Output
```
	"microsoft"
	"amazon"
	"google"
```

**LPUSH** always pushes the element at the beginning of the list, like stack.

**RPUSH** org "vizury" //This command RPUSH pushes the element at the end of the list
so LRANGE org 0 -1 gives

	"microsoft
	"amazon"
	"google"
	"vizury"

Likewise, we can pop out elements from the list. Either from the beginning or from the end.
Example: 
```
	LPOP org // removes the top element from the list
	RPOP org //removes the last element from the list	
```
So we see that, we use the above commands to make the list either like a queue or a stack.
Popping out even if the list is empty gives us "nil"

**LRANGE**

This command is used to display the elements of the list. The command takes three arguements. LRANGE students 0 -1
The first argument is the name of the list. The second element is the index of the starting element. The third argument is the index of the last element. So all the elements between these given indexes will be displayed.

Lets say we a list with the name "names" as follows:
```
0 : "avi"
1 : "jacob"
2 : "ballu"
3 : "Jason"
```
"LRANGE names 0 1" will give us "avi" and "jacob" since these two names are present from index 0 to index 1.

"LRANGE names 0 0" will give me only "avi"

"LRANGE names 0 2" will give "avi","jacob" and "ballu"

The "-1" in third argument represents the last element of the list. So
"LRANGE names 0 -1" will fetch elements from the beginning of the list to the end of the list.
Likewise "-2" represents the second last element and so on.

So "LRANGE names 1 -2" will start displaying element from index 1 till the second last element. So in this case, it represents "jocab" and "ballu"

If no proper index are provided then, it does not return error but it returns an empty list.

**RPOPLPUSH**

The syntax of this command is 
```
RPOPLPUSH source destination 
```
where souce and destination are lists.
This command pulls put the last element from the source and puts it into the head of the destination.

Redis is significantly used to push message into the producer, and then pop message from  this producer and deliver it to the consumer, where the consumer processes the message.

But why should we use RPOPLPUSH command when simple messaging queue can be obtained by using RPUSH/LPUSH and RPOP/LPOP.

**REASON**: RPOPLPUSH provides us the reliable queue.
Lets say when the consumer just receives the message and the network is down or the consumer crashes then the message could be lost. But what RPOPLPUSH does is, the moment consumer receives the message, it puts the message into the processing list at the same time. Hence, we can get message from the processing list. RPOPLPUSH uses LREM command to remove message from the queue.

Another significance of RPOPLPUSH is the circular list.
Using RPOPLPUSH with the same source and destination, allows us to iterate through the list. So if there are multiple clients adding messages to the list, this command will help us to iterate the list from different clients where he/she will be able to view the updated list.

Eg: Open few clients, add different elements into the list from different clients and use RPOPLPUSH listname listname to iterate through the list.

# Source
REDIS (http://redis.io/topics/quickstart)

Installation and running
http://redis.io/download in the 'installation' paragraph.

Default server port: **6379**

Starting redis server
redis-3.0.3/src/redis-server

Starting redis client
redis-cli

# COMMANDS
**KEYS ***  ---- gets all the list and sets and other data structures

**DEL** datastructure_name //Deleting the datastructure list,set etc

**FLUSH DB** - Deletes all the keys(datastructure) of redis

**TYPE** datastructure_name //Finding the type of datastructure

**ZADD** setName number value
Eg: 
```
        ZADD setName 1 "one"
	ZADD setName 3 "three"
	ZADD setName 2 "two"
```	
	Will add elements in the set with "setName" but in the sorted order with respect to the key.

**ZRANGE** setName 0 -1

So ZRANGE setName 0 -1 will give me
```
one
two
three
``` 
which are sorted based on the keys(also called as scores)

Like wise:
**ZRANGE** setName 0 -1 WITHSCORES will give us the values along with the scores.

**ZRANGE** setname value
Eg: ZREM setName "two"

**SMEMBERS** set_name //viewing the members of set

**HGETALL** hash_name // viewing all the key values of hash