This page documents various guides for using *embtomcatwebdav* in MS Windows. 
This guide is based on MS Windows 10 (home edition)

Note that Java JDK >= 1.8 (Java 8 and above) needs to be installed prior.

## Running embtomcatwebdav in the command line command prompt / shell

Many (MS Windows) users are less familiar with working in a command prompt / shell. However, it is better to run embtomcatwebdav from the command prompt/shell as the options are specified on the prompt and logs are presented as text.

To start the command prompt, click/goto [Start] menu and type or search for ``cmd``. Command Prompt should be offered as an option, select that
and a command prompt Window should open. Common commands for navigating around are ``dir`` ``dir /w`` (list directory) and ``cd`` (change directory).

After you navigated to the directory containing the downloaded release jar file, you can then run the embtomcatwebdav jar file using

```java -jar embtomcatwebdav-0.8.0.jar```

In the example below, running with ``-h`` which list the options available.
![running in a command prompt](https://github.com/ag88/embtomcatwebdav/blob/main/web/wiki/cmd1.png)

To run the embtomcatwebdav literally, you can run it with

```java -jar embtomcatwebdav-0.8.0.jar -U```

![running in a command prompt](https://github.com/ag88/embtomcatwebdav/blob/main/web/wiki/cmd2.png)

In the above example, you can then point your web browser (e.g. Edge, Chrome etc) to ``http://localhost:8080/webdav``, which should present a web page
of the Upload servlet. The files that you see in the directory on the web page should be the directory that you run embtomcatwebdav-0.8.0.jar from.
This can be changed by specifying it using the ``-P`` option or in the config file, see the main readme page for the details.

## Running embtomcatwebdav in Windows on an actual network interface

By default, embtomcatwebdav runs on ``http://localhost:8080/webdav``, this is normally only accessible on the local computer.
To run it on the network interface you need to specify the **IP address** using the ``-H`` or ``--host`` option. To get the IP address
run in the command prompt:

``ìpconfig``

This should display your IP address for your host/PC.
![running ipconfig to determine ip address](https://github.com/ag88/embtomcatwebdav/blob/main/web/wiki/cmd1ip.png)

To run the embtomcatwebdav literally on the network interface, you can run it with

```java -jar embtomcatwebdav-0.8.0.jar -U -H ip_address```
e.g.
```java -jar embtomcatwebdav-0.8.0.jar -U -H 192.168.1.171``` in the example above.

![running embtomcatwebdav on specific ip address](https://github.com/ag88/embtomcatwebdav/blob/main/web/wiki/cmd2ip.png)

In the above example, you can then point your web browser on your remote device (e.g. phone, e.g. Android, iPhone, etc) to ``http://ip_address:8080/webdav`` (e.g. ``http://192.168.1.171:8080/webdav`` in the example above), which should present
a web page of the Upload servlet.

Note that running this on a real network interface means that practically your files are accessible on this web page remotely. 
And with the upload servlet, it is possible to upload files into the directories accessible. Hence, secure it with authentication.
E.g. using the ``-u`` or ``--user`` option, that would make embtomcatwebdav prompt for a login with your specified user and password,
and prevent unauthorized access. It is also recommended to use the -D (digest) option. These can be specified in a config file.
Kindly review the main readme about this.

The author is currently reviewing if improvements can be made in subsequent releases/versions that simplify running this on an
actual network interface without having to find the interface *IP address* manually currently.

For those who may be wondering if it is possible to use a *hostname*, the trouble is that the hostname has to be a valid DNS
domain name, so that when the web browser access embtomcatwebdav, it would pass the *hostname* literally. And if that doesn't match
config e.g. using -H host, you'd get a 404 not found error instead. This complication is simply because in our 'complicated' world,
Apache Tomcat does *virtual hosting*, so that a single IP address can host a multitude of domain (host) names.



