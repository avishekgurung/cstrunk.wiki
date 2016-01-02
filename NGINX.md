# Walk Through
## Web server and Server
Lets clarify some fundamentals first. When we create a project and want to host it, then what do we normally do? All our codes and files etc are bundled and uploaded to hosting machine, like go-daddy or amazon ec2 machine. So these hosting machines are our server. But after uploading them in our server, we need to unbundle them (or open them), might have to connect to proper DB, might have to set some proper configuration, and the finally host them using web server. So in this case, the webserver are like Apache, node.js server etc.

##Instances of server
In general, Instances of server simply means opening a new port from the server to the external world to interract with the server. Our host machine has ONE IP address. And in this host machine, we can run different applications (which might talk to one another). Eg, we might host an app build in Node.js, another app build in Python, etc. These might or might not talk to one another. Since one or more apps are hosted in same machine. They can be differentiated with the help of different ports. 

LOCALHOST
We know that the IP address is an identification number for a computer. The ip address 127.0.0.1 is always signifies the local host computer, meaning this is the 'host' computer and locally its ip address is 127.0.0.1. Now by default, this IP address is mapped to the domain name "localhost".

Whenever, we give any domain name in the browser like 'http://mywork.com', the computer first checks this name 'mywork.com' locally in the host file (/etc/hosts in ubuntu). If it finds the name mapped to a certain IP address, then it will hit that IP else it will hit the DNS(Domain Name System) server with that name, get the IP and hit that server. DNS server are located physically at different locations. They might not be revealed because doing so, it might come under attack. If the hackers are able to change the mapping of name with IP then it can be a serious problem.

In Linux, we do the above mentioned mappings in /etc/hosts file.
One or many names can be mapped to one IP address as follows:

127.0.0.1 myproject.app mywork.com localhost

So in the above case, three names are mapped to one single IP. So if we our project is running at port 3000, then we need to hit the URL
http://myproject.app:3000
http://mywork.com:3000
http://localhost:3000
All of them will deliver the same result.

Many viruses try to change the host file of our computer. Say if they set the mapping as 134.33.11.2 to amazon.com, then everytime we hit amazon, it will be redirected to 134.33.11.2 which they could be using for phising or other tricks.

So far we have seen that to access the project running in local host, we are using URLs like 'http://myproject.app:3000'. But normally, we just give the domain name without any port. Now the host IP 127.0.0.1 is the IP of a 'server' on which the application is hosted. Now the port in which the application has to run in this hosted computer has to be determined by web server. So in this case, our web server runs the application in 3000. And which port to hit with the particular domain name can now be determined by PROXY SERVER. In our case, we will discuss NGINX as the proxy server and solve this issue.

This is just for localhost, in real life, the IP with port is mapped to a particular domain name. The main objective for us to use NGINX is for load balancing.


#NGINX
Nginx is an open source server and a proxy server. We will use nginx for load balancing. It build to address C10K problem (hitting a server with 10k concurrent request). We use nginx to distribute load over different servers, meaning if a large number of requests comes and if we have couple of servers, then we can effectively divide these requests to our servers.

```
Install nginx 
sudo apt-get install nginx
```
Once installed hit the link localhost:80, we get an affirmative page 'Welcome to nginx'.

##LOAD BALANCING
There are three ways in which nginx does the load balancing and they are

round robin
least connected
iphash

**Round Robin:** Say we have 2 servers set up, and 'n' request arrives. So the first request goes to server1, 2nd goes to server2, 3rd goes to server1, and it continues.

**least connected:** Say we have 5 servers set up and a request arrives. The request goes to that server which has the minimum request.

**iphash:** Say we have 2 servers. A request comes which is served by server2. Next time, the request comes from same IP, the request is routed to server2 and not to any other server.

Configuration
The configuration of nginx can be done in /etc/nginx/ location. The main configuration file is nginx.conf file. Configuration of nginx for load balancing is pretty simple. The configuration of http is done in http block 
```
http{
	
}
```
Likewise, for https and mail is done in https and mail block.


Lets look into the configuration of load balancing and then we will do some thorough example. For load balancing http site, the configuration must be as follows:
```
upstream app_domain_name {
    least_conn;
    server 127.0.0.1:3000;
    server 127.0.0.1:4000;
}

server {
    location / {
            proxy_pass http://app_domain_name
    }
}
 
``` 

In /etc/hosts file
```
127.0.0.1 app_domain_name
```

Hit the browser
```
http://app_domain_name
```

nginx first looks into server block and finds 'app_domain_name', which is the name of the domain. Now for this domain name, it looks into upstream with this name 'app_domain_name'. Now in the upstream blog, we have first defined the type of load balancing as least connection, if we do not give anything, it will be round robin by default. Next we have defined two servers, the servers can be the IP address(with or without port) or domain name.
 

Like wise, there can be multiple server blogs and for each server blogs we can have corresponding upstream blog. 
***NOTE***
1. The /etc/nginx has site-available and site-enabled folder. The site available folder can store all the available sites. Like wise, the site-enabled folder can hold all the app that are live. Because, this folder is included in the nginx.conf file. Here it is
```
include /etc/nginx/sites-enabled/*;
```
2. The log and access files are generated by the using the following statements in the http block.
```
access_log /var/log/nginx/access.log;
error_log /var/log/nginx/error.log;
```
3. The statements must always end with semicolon.
4. Once the files are changed we need to restart the nginx with
```
service nginx restart
``` 
If the restart fails, we can check where it went wrong by:
```
nginx -t
```
