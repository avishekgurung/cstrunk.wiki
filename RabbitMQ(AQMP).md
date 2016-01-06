#Introduction

RabbitMQ is a **message broker**. It ideally acts like a real life broker. It takes a message from one program and delivers it to the other program. Few terminologies needs to be kept in mind:

**Producer**:  is a program that produces a message.

**Queue**:  is a storage or a buffer(infinte) that stores the message. Queue resides inside RabbitMQ.

**Consumer**:  is a program that receives the message.

The producer will pass the information to the queue. The RabbitMQ delivers the message to the consumer. Thats it!

##Significance of RabbitMQ

1. **Cross App Communication:** The producer, the queue and the consumer does not have to reside in a same machine. Thats what is the significance of RabbitMQ. Applications built in different platforms residing at different machines can communicate with one another through RabbitMQ. (Best to build chat applications like I build)

1. **Load Balancing:** The task can be distributed among different workers concurrently thus helping us on balancing the load. So large number of task can be distributed and done parallely.

1. **Data Persistence:** The information sent across the network persists and are not lost easily (even if the RabbitMQ server is down).

RabbitMQ uses Advance Messaging Queue Protocol(AMQP). There are different clients of RabbitMQ for different languages. **Pika** is the one for Python.

##Installation
We can simply download the debian file from the 'https://www.rabbitmq.com/download.html' and run it. To install pika, we can simply run the command using pip(Python Package Index):
```
sudo pip install pika
```
RabbitMQ has a web interface, where can view and edit many things. For that, we need to install the plugin
```
sudo rabbitmq-plugins enable rabbitmq_management
```
Now hit the url: http://localhost:15672

#Basic 
Lets try one basic example and understand it.

File: producer.py
```
import pika

connection = pika.BlockingConnection(pika.ConnectionParameters(host='localhost'))
channel = connection.channel()
channel.queue_declare('myqueue')
channel.basic_publish(exchange='',routing_key='myqueue',body='Hellow World')
connection.close()
```
File: consumer.py
```
import pika

def callback(ch,method,properties,body):
	print(body)

connection = pika.BlockingConnection(pika.ConnectionParameters(host='localhost'))
channel = connection.channel()
channel.queue_declare('myqueue');
channel.basic_consume(callback,queue='myqueue',no_ack=True)
channel.start_consuming()
```

**Steps:**

1. Run the consumer.

1. Run the producer.

1. The output will be fetched in the consumer.

**Explanation**
Lets start from producer.py. First we need to establish a connection to the broker(RabbitMQ). We give the host as 'localhost'. If its not localhost, we give the IP of a host. If we try to send message to the host that do not exists then RabbitMQ will trash the message..

Then, we declare a queue called 'myqueue'. We just want to make sure that the queue exists. If the queue already exists, then this line of queue declaration can be omitted. But running this line, multiple times, will not have any negative effect too.

**RabbitMQ does not allow us to redeclare an existing queue** 

Then we simply emit the message using **basic_publish** method. **Actually, in RabbitMQ we do not send an information directly to the queue, but we always use an exchange to do so**. But here, we are just giving some blank exchange to make it simpler. **The routing_key is the name of the queue**.  And the body is the message that we want to send.

At the consumer side, we establish a connection as in producer. We again declare the queue to be on the safer side. This line can be ignored if the queue exists as it just creates the queue if the queue('myqueue') does not exists. 

Then we use basic_consume to listen to the particular queue. The start_consuming method goes on listening to the queue.

**Try This**
Run the producer program for 4 times while the consumer program is not running. Now look into the RabbitMQ Interface into the 'queues' tab. In the 'queued message' section, you will see that there are 4 messages that are queued. 

Now after sometime, run the consumer program. You will receive all the messages that was sent earlier. So we see that the **messages are not lost and are retained.**

#Work Queues 
Here we will understand the importance of RabbitMQ and how the load balancing is done and how to make the data persists even if the servers are down.

Lets say that to process a word with one '.' will take 1 second to process, two '.'s takes 2 second to process and so on. Eg avi. -> 1s, gur... -> 3s etc.

File: producer.py
```
import pika

activitiesList = [
'eat.....',
'cook.........',
'sleep....................',
'breath......',
'swim.....',
'sing.',
'dance................',
'play..............................',
'walk.................',
'gym.....................................................',
'study....................................',
'travel..',
'bath............']

connection = pika.BlockingConnection(pika.ConnectionParameters(host='localhost'))
channel = connection.channel()
channel.queue_declare(queue='activities',durable=True)
for element in activitiesList:
	channel.basic_publish(exchange='',routing_key='activities',body=element,
		properties=pika.BasicProperties(delivery_mode=2))
connection.close()
```
File: consumer.py
```
import pika
import time

def callback(ch,method,properties,body):
	print('Received task '+body.replace(".",""))
	time.sleep(body.count('.'))
	print('Completed task '+body.replace(".",""))
	ch.basic_ack(delivery_tag=method.delivery_tag)

connection = pika.BlockingConnection(pika.ConnectionParameters(host='localhost'))
channel = connection.channel()
channel.queue_declare('activities',durable=True);
channel.basic_qos(prefetch_count=1)
channel.basic_consume(callback,queue='activities')
channel.start_consuming()
```

Open three terminals. In two terminals, run the consumer first. In the third terminal run the producer. We will see that the task will be distributed among the consumers concurrently. Likewise, if we create multiple consumers or workers, the task will be distributed to them concurrently. This happens in Round Robin fashion. First task goes to consumer1, second task to consumer 2 and so on.

We see that we introduced many flags in the producer and the consumer scripts. Lets see their meaning.

**durable=True**

Say while, the consumer and producer programs are running, RabbitMQ server goes down. Then, this flag, durable=True allows us to retain the task in the queue. So it makes the queue persistent.

**delivery_mode = 2**

Likewise, to perist the message when RabbitMQ server is down, we use this attribute with value 2.

**prefetch_count=number**

Say we have 5 task from producer. We have two consumers. Now the RabbitMQ will distribute task as follows: Task 1,3 and 5 will go to worker1(consumer1) and task 2 and 4 will go to consumer2. Now say, consumer1 goes down due to some problem, then the tasks that was assigned to consumer1 will be lost.

So inorder to avoid this, we can ask RabbitMQ to assign only 'n' number/s of task to a consumer. And once this 'n' number of task/s is finished, then RabbitMQ will give another n task.

So this is done by prefetch_count. We normally keep its value 1 so that only when the consumer has finished 1 work, we give them another. This is also called the concept of **fair dispatch**.


#PUBLISH and SUBSCRIBE
So far, we have gone through how to send and receive message by sending them in a queue. But the core Model of RabbitMQ is that, we never send message to the queue directly as already specified before. We use **exchange**. 

An exchange is like a layer between the producer and the queue/s. The producer should just send a message to the **exchange**, specifying the queue/s and that's all. It should not worry whether the messages are delivered or not, it should not also worry who the consumer/s are. This is the main model of RabbitMQ.

```				
					|------Q-------C
P -------- X -------|
					|------Q-------C	
```
Please see the diagram carefully. Whereas the producer sends message to exchange and exchange sends it to the queue. The consumer receives the message from the queue and not from the exchange.

File: emit.py
```
import pika
connection = pika.BlockingConnection(pika.ConnectionParameters(host='localhost'))
channel = connection.channel()
channel.exchange_declare(exchange='logs',type='fanout')
print("Enter message. Press q to quit")
while True:
	message = raw_input()
	if message == 'q':
		break
	channel.basic_publish(exchange='logs',routing_key='',body=message)	
connection.close()	
```

File: on.py
```
import pika
connection = pika.BlockingConnection(pika.ConnectionParameters(host='localhost'))
channel = connection.channel()
channel.exchange_declare(exchange='logs',type='fanout')
result = channel.queue_declare(exclusive=True)
queue_name = result.method.queue
channel.queue_bind(exchange='logs',queue=queue_name)

print("Ready to receive logs")
def callback(ch,method,properties,body):
	print(body)
channel.basic_consume(callback,queue=queue_name,no_ack=True)	
channel.start_consuming()
```

There are different type of exchange like  **direct,fanout,headers** and **topic**. The fanout exchange will put the message to all the queues, the direct will pass the message only to the particular queue mentioned.

On emit, we have kept the name of the queue as blank(routing_key param) and on emit, we declare queue with exclusive = True. Here, we are not definning some permanent queues. We just want to create a random queue, whose name will be automatically set by the RabbitMQ.
```
result = channel.queue_declare(exclusive=True)
#result contains all the attributes of the queue created
``` 
And exclusive = True will destroy the queue once the consumer is disconnected.

We need to bind the exchange and the queue together.
Now while receiving we fetch the information from the queue, so we are using queue_name in the basic_consume method.

The implementation of pub/sub using exchange type=direct is done here.

File: producer.py
```
import pika

connection = pika.BlockingConnection(pika.ConnectionParameters(host='localhost'))
channel = connection.channel()
channel.queue_declare('chatQueue')
channel.exchange_declare(exchange='chatExchange',type='direct')
channel.basic_publish(exchange='chatExchange',routing_key='chatQueue',body='Hellow World')
```

File: consumer.py
```
import pika

connection = pika.BlockingConnection(pika.ConnectionParameters(host='localhost'))
channel = connection.channel()
queue = 'chatQueue'
channel.queue_declare(queue)

def callback(ch,method,properties,body):
	print(body)
channel.queue_bind(exchange='chatExchange',queue='chatQueue')	
channel.basic_consume(callback,queue=queue,no_ack=True)	
channel.start_consuming()
```
**Imp**
Its necessary to keep **no_ack=True**, because if we remove this parameter then, the acknowledgement will be True by default. So every time, the consumer gets the message, it must return an acknowledgement by using the line
```
ch.basic_ack(delivery_tag=method.delivery_tag)
```
in the callback method. And if we do not have this line, then RabbitMQ thinks that the message did not reach the consumer so it will again put them in the queue. So if stop the consumer and run it, all the messages that was sent before will appear. 

So in order to avoid that, we either return an acknowledgement from the callback function or set **no_ack** flag as True. 


#Command Lines
sudo rabbitmqctl list_queues

sudo rabbitmqctl list_exchanges