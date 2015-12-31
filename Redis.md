# Intro
Redis is an open source, advanced key-value data store and a serious solution for building high-performance, scalable web applications. I used Redis to connect two applications together for chat. 

Redis is a key value data store, but its not like a traditional key-value data store where the values are only Strings. But in redis, the values can be complex data structures. So in Redis we have keys whose values can be different data structures like string, list, hash, set, sorted set etc. 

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

# DATA STRUCTURES in REDIS
These are the data structures that are supported in redis:

## Strings
The string is the simplest value a 'value of a key' can have in Redis. Since keys are always strings in Redis, so its like mapping strings with strings.

```
SET firstname "Avishek"
SET lastname "Gurung"
GET firstname --> gives me Avishek
GET lastname --> gives me Gurung
```

## LIST
List is one of the data type in Redis. Here, the value of the key will be List. List is simply a lists of strings which are sorted by insertion order. We can add elements to the beginning(left) of the List or to the end(right) of the List. So we can use list either as a queue or a stack.

Inserting element into the head/left is done by **LPUSH** and inserting element at the tail/right is done by **RPUSH**. Likewise, removing element from the head/left is done by **LPOP** and removing element from the tail/right is done by **RPOP**. Viewing the elements of the list is done by 

**LRANGE** list-name(key) start end

The start represents the start element and end represents the end element. So it will display all the element from start to end(including end element). The last element is represented by -1, 2nd last by -2 and so on. So in order to view all the elements of the list, we use 
```
LRANGE list_name 0 -1
```
Example of using list
```
LPUSH fruits apple #inserts apple
LPUSH fruits mango #inserts mango at top
RPUSH fruits orange #inserts orange at botton
RPUSH
LRANGE fruits 0 -1 #mango -- apple -- orange --  grapes
LRANGE fruits 0 1 #mango -- apple
LRANGE fruits 2 -2 #orange
LPOP fruits #removes mango
RPOP fruits #removes grapes
```

Popping out even if the list is empty gives us "nil"

**RPOPLPUSH**

The syntax of this command is 
```
RPOPLPUSH source destination 
```
where source and destination are lists.
This command pulls put the last element from the source and puts it into the head of the destination.

Redis is significantly used to push message into the producer, and then pop message from  this producer and deliver it to the consumer, where the consumer processes the message.

But why should we use RPOPLPUSH command when simple messaging queue can be obtained by using RPUSH/LPUSH and RPOP/LPOP.

**REASON**: RPOPLPUSH provides us the reliable queue.
Lets say when the consumer just receives the message and the network is down or the consumer crashes then the message could be lost. But what RPOPLPUSH does is, the moment consumer receives the message, it puts the message into the processing list at the same time. Hence, we can get message from the processing list. RPOPLPUSH uses LREM command to remove message from the queue.

Another significance of RPOPLPUSH is the circular list.
Using RPOPLPUSH with the same source and destination, allows us to iterate through the list. So if there are multiple clients adding messages to the list, this command will help us to iterate the list from different clients where he/she will be able to view the updated list.

Eg: Open few clients, add different elements into the list from different clients and use RPOPLPUSH listname listname to iterate through the list.

##HASH
Here, the value of a key will be a **hash**. Meaning, we have a string representing the key. The value of this key will be a **hash**. To add one key-value at a time, we use **HSET**. To fetch one value at a time, we use **HGET**. If we want to add multiple key-values we is **HMSET** and to fetch mutiple values, we use **HMGET**. And to fetch all the key value pair we use HMGETALL.

So here are the syntax and example of all. Lets say we have key called 'person'. For this key, we will store a hash.
```
HSET person name 'Avishek Gurung' #for person, we are storing key(name) and value('Avishek Gurung')
HGET person name # 'Avishek Gurung'
HMSET person age 22 salary 123.45 
HMGET person age salary # 22 and 123.45
HGETALL # fetches all the key and values of 'person'
```

##SET
Here, the value of a key will be a **set**. Meaning, we have a string representing the key. The value of this key will a **SET**. The set follows its generic behaviour like, the insertion order is not guarranteed and it has only unique elements(no duplicate elements).
```
SADD numbers 1 2 3 # adds 1 2 and 3
SADD numbers 1 2 3 4 # adds only 4
SADD numbers 2 # adds nothing
SMEMBERS numbers #gets all the members of the set
```
##SORTED SET
Here, the value of a key will a **sorted set**. Meaning, we a string representing the key. The value of this key will be a **sorted set**. We add an element to the set along with the score of the element. And the elements are then stored based on their score. Hence, the name sorted set.
```
ZADD toppers 3 'Manoj KC'
ZADD toppers 2 'Sanjoy Shukla'
ZADD toppers 1 'Avishek Gurung'
ZRANGE toppers 0 -1 # will give me names which are sorted based on the scores of the students
ZRANGE toopers 0 -1 WITHSCORES #gives me sorted names with scores
```

So these are the basic data structures. Redis is vast that can be used for **clustering** etc. So far, we have just touched the basic of redis.

## COMMANDS
KEYS *  ---- gets all the list and sets and other data structures

**DEL** datastructure_name //Deleting the datastructure list,set etc

**FLUSH DB** - Deletes all the keys(datastructure) of redis

**TYPE** datastructure_name //Finding the type of datastructure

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

# Sources
REDIS (http://redis.io/topics/quickstart)

Installation and running
http://redis.io/download in the 'installation' paragraph.

Default server port: **6379**

Starting redis server
redis-3.0.3/src/redis-server

Starting redis client
redis-cli
