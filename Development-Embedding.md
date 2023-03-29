# Development/Embedding

## Maven coordinates

Since v0.3.3 this is released to maven central.
https://central.sonatype.com/artifact/io.github.ag88/embtomcatwebdav/0.3.4
```
<dependency>
    <groupId>io.github.ag88</groupId>
    <artifactId>embtomcatwebdav</artifactId>
    <version>0.3.4</version>
</dependency>
```
- v0.3.3 added runserverfork() method which lets apps embedding this to run the server in a standalone thread. By default, runserver() method blocks, apps embedding this can call runserverfork() instead.
- v0.3.4 fixed a bug related to race conditions in isRunning() method and runserverfork()

## Embedding

This app can be embedded, to see how this can be done, take a look at the unit tests in
[src/test/java](https://github.com/ag88/embtomcatwebdav/blob/main/src/test/java/io/github/ag88/embtomcatwebdav/WebDavServerTest.java).
Basically, create a new [WebDavServer](https://github.com/ag88/embtomcatwebdav/blob/main/src/main/java/io/github/ag88/embtomcatwebdav/WebDAVServerThread.java)
object, setup all the instance variables as desired using the getters and setters methods and call [runserver()](https://github.com/ag88/embtomcatwebdav/blob/99163bd8e5a90691da2f51351068a3677e32f102/src/main/java/io/github/ag88/embtomcatwebdav/WebDavServer.java#L185) or
[runserverfork()](https://github.com/ag88/embtomcatwebdav/blob/99163bd8e5a90691da2f51351068a3677e32f102/src/main/java/io/github/ag88/embtomcatwebdav/WebDavServer.java#L336) method.

v0.3.4, v0.3.3 added runserverfork() method which lets apps embedding this to run the server in a standalone thread.
By default, runserver() method blocks, apps embedding this can call runserverfork() instead.
``runserverfork()`` method returns a [WebDAVServerThread](https://github.com/ag88/embtomcatwebdav/blob/main/src/main/java/io/github/ag88/embtomcatwebdav/WebDAVServerThread.java)
 object. This is the thread the server is running on. You may want to keep it in an instance variable for shutdown later, e.g.
```
WebDavServer webdavserver = new WebDavServer();
// this is the path/directory/folder served
webdavserver.setPath(System.getProperty("user.dir")); 
// this is the Tomcat work folder, this must be a valid directory
// if this is null it would create a folder [user.dir]/tomcat.port 
// and use that as Tomcat's work folder
webdavserver.setBasedir(System.getProperty("user.dir")); 
webdavserver.setHost("localhost");
webdavserver.setPort(8080);
webdavserver.setUser("user");
webdavserver.setPasswd("password");
webdavserver.setUrlprefix("/webdav");
// the above setup the WebDAV server running at http://user:password@localhost:8080/webdav

// note that runserverfork() actually start and run the server in its own thread
WebDAVServerThread thread = webdavserver.runserverfork();
... do other things
// shutdown the server
thread.getServer().stopserver();
thread.interrupt(); 
```
There are some race conditions as Tomcat takes some time to startup (possibly a few seconds).
Hence, for more stable embedded operations, after calling runserverfork(), use e.g. Thread.sleep(2000),
to pause for a while before doing other operations that interact with the server.

