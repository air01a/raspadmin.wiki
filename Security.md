## Consideration

Raspadmin is supposed to be used only on local networks for administrate your raspberry pi device. However, if you enable NAS capabilities, it's could be wonderful to make it accessible from everywhere on Internet. Of course, you increase the risk of seeing your device hacked.
In order to avoid big security breach, Raspadmin includes a security module. 

## SSL

It is always better to avoid to send your raspberry pi credentials through an unsecure channel. As HTTP is a cleartext protocol, a bad guy sniffing the network which you are connected could easily intercept all the information.
To avoid that, I strongly recommand you to use the SSL protocol (TLS). This protocol will crypt all communication. 

## Protection against CSRF attacks

According to Wikipedia : "Cross-site request forgery, also known as a one-click attack or session riding and abbreviated as CSRF (sometimes pronounced sea-surf) or XSRF, is a type of malicious exploit of a website whereby unauthorized commands are transmitted from a user that the website trusts."

To summarize, if your are connected to the raspadmin interface, and that someone sent you an email with a malicious script that forces your browser to send an HTTP POST data to the interface, this request will be executed.
This type of attacks works because you only need to send the right cookie to the interface. This cookie tells the application that your are already connected, and that your are a trusted user. Each time you go to the interface, your browser will automatically send this cookie. 
To protect your from this kind of malicious activity, Raspadmin creates a second temporary variable which has to be sent every time a POST request is made (the name of this variable is alphanum_token). If this variable is missing, the post request won't be processed. 
Since the remote attacker cannot guess this variable, he will not be able to forge the correct HTTP Form.

## GET and POST variables
Many attacks are based on specially crafted GET and POST variables. This is known as injections attacks. For example, suppose that your application is waiting for an id (an integer) send through a get request :   
```
http://yoursite/id=3
```
And this application execute the following SQL query :
```
req=SQL("SELECT password FROM user WHERE id="+id).
```
If an attacker send an id that is not expected:
```
http://yoursite/id=3;UPDATE password SET password='toto'
```
The SQL query will be :
```
req=SQL("SELECT password FROM user WHERE id="+"3;UPDATE password SET password='toto'")
```
So, the SQL engine will execute the request:
```
SELECT password FROM user WHERE id=3;UPDATE password SET password='toto'
```
And all your users will now have the password 'toto'. This is not good at all !

There is different ways to protect against this attack. The first is to use "SQL Prepared statement" and is related to developement. Another way is to check if the variable id is really an integer, and not something else.

In raspadmin, all variables names must respect some rules. The first part of the variable must be its expected type, followed by an "_", and then the real name of the variable. 

For example, the var _"id_user"_ means the variable _"user"_ with a type _"ID"_. 

Raspadmin will then validate that this variable is really an integer, and if not, will raise an error.