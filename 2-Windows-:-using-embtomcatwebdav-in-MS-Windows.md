This page documents various guides for using *embtomcatwebdav* in MS Windows. 
This guide is based on MS Windows 10 (home edition)

Note that Java JDK >= 1.8 (Java 8 and above) needs to be installed prior.

## Running embtomcatwebdav in the command line command prompt / shell

Many (MS Windows) users are less familiar with working in a command prompt / shell. However, it is better to run embtomcatwebdav from the command prompt/shell as the options are specified on the prompt and logs are presented as text.

To start the command prompt, click/goto [Start] menu and type or search for ``cmd``. Command Prompt should be offered as an option, select that
and a command prompt Window should open. Common commands for navigating around are ``dir`` ``dir /w`` (list directory) and ``cd`` (change directory).

After you navigated to the directory containing the downloaded release jar file, you can then run the embtomcatwebdav jar file using

```java -jar embtomcatwebdav-0.8.2.jar -h ```

which list the options available.
![running in a command prompt](https://github.com/ag88/embtomcatwebdav/blob/main/web/wiki/cmd1.png)

To run the embtomcatwebdav literally, you can run it with

```java -jar embtomcatwebdav-0.8.2.jar```

![running in a command prompt](https://github.com/ag88/embtomcatwebdav/blob/main/web/wiki/cmd2.png)

In the above example, you can then point your web browser (e.g. Edge, Chrome etc) to ``http://localhost:8080/webdav``, which should present a web page
of the Upload servlet. The files that you see in the directory on the web page should be the directory that you run embtomcatwebdav-0.8.0.jar from.
This can be changed by specifying it using the ``-P`` option or in the config file, see the main readme page for the details.

The normal way to stop that when running from a command prompt is simply to press control-c in
the command prompt window.

Note that you can normally run it by simply double clicking the icon. The trouble is that
it seemed there is 'nothing', but that actually it is running. Point your web browser to
``http://localhost:8080/webdav``, and you would see the upload servlet.

To stop it after you simply 'double click' that, launch the task manager, right click on the task bar to find it.
In Task manager look for a process java binary or some such app matching it that is running and kill it.

## Running embtomcatwebdav in Windows on an actual network interface

To run embtomcatwebdav on actual network interface. Kindly use a [release jar](https://github.com/ag88/embtomcatwebdav/releases/latest) 0.8.1 or later. And review the main Readme in the section on [Running embtomcatwebdav on an actual network interface](https://github.com/ag88/embtomcatwebdav#running-embtomcatwebdav-on-an-actual-network-interface)
