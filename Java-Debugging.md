## Reading the logs
Application logs are located at `server/logs/application.log`.

> [!Tip]
> `System.out.println()` is not logged to the application.log file, you'll need to use the logger if you want to persist your logs to the logfile for further debugging. The log file is also reset when the application starts.

You can change the logging levels by editing [conf/logback.xml](https://github.com/civiform/civiform/blob/main/server/conf/logback.xml). You'll also need to update logback.xml to explicitly include the logger class you want to log.

A good way to see if something is happening, or how often it's happening, is to log when it happens and then `grep` the logs for that message. Using a unique identifier, like your username, can make it easier to grep for multiple interesting log lines. For example:
1. Add `LOGGER.debug("atlee - just entered method");` where you're investigating.
2. Clear the application logs before you perform the action you're testing with `$ truncate -s 0 server/logs/application.log`.
3. Perform the action.
4. Count the number of times the action occurred with `grep -c "atlee - just entered method" server/logs/application.log`.

## Setting up your debugger

### IntelliJ

Note: we have an example of setting up a debugger in IntelliJ, which is available on Linux, OSX, and Windows. We recommend IntelliJ strongly, since our application is a mix of Scala and Java code, and IntelliJ is the best tool we know that will follow code references and correctly handle code-completion in mixed Java and Scala code.

Open your list of run/debug configurations.

![open run/debug configurations](https://i.imgur.com/LJHe43d.png)

Click "Edit configurations".

![Click 'edit configurations'.](https://imgur.com/pGgzgr9.png)

Add a new configuration

![Add a new configuration](https://imgur.com/ELrzsML.png)

of the "remote debug" type.

![Use the remote debug option.](https://imgur.com/t3GJtY2.png)

The page should prepopulate with most of these options - fill in `8457` for the port.

![Fill in the port, 8457, and check the rest of the settings.](https://i.imgur.com/hpWWwYp.png)

## Running the debugger

First, run `bin/run-dev` to run a debuggable process. You'll know it's debuggable if it prints `Listening for transport dt_socket at address: 8457` in the startup logs. Then, click the bug icon to start debugging with your new debug configuration. You should see this: ![Debugger example.](https://imgur.com/NHbx2Km.png)

## Connecting a Profiler like JDK Mission Control
Connecting a profiler directly to the JVM is difficult when the jvm is in a docker container in a Codespace, so instead we run the profiler and then copy the file back to our local machine and open it with JDK Mission Control.

Not all these steps may be necessary, but they're what worked for me.

1. In bin/lib/docker.sh, add `-Dcom.sun.management.jmxremote.port=8080 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false` to the `docker exec` command in `docker::dev_and_test_server_sbt_command()`, so it looks like
   ```sh
   docker exec -it $server_container_name ./entrypoint.sh -jvm-debug "$server_container_ip:$1" -Dsbt.offline -Dcom.sun.management.jmxremote.port=8080 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false $2
   ```
1. In the Docker side panel in VS Code, right click on the container running `civiform-dev` and select `Attach Shell`
1. In the shell that opens, run the Java Flight Recorder commands to start and stop the flight recorder. JFR docs are [here](https://docs.oracle.com/javacomponents/jmc-5-4/jfr-runtime-guide/run.htm#A1118227).
   1. Use `jcmd` to list the running java processes determine the PID of the server.
   1. Start a recording with `jcmd <pid> JFR.start duration=5m filename=test_flight.jfr`
   1. Let the recording finish on its own, or end it with `jcmd <pid> JFR.stop name=1` where "name" is the name of the flight. The first flight is `1`.
1. Copy the file back to your local machine.
  1. The flight recorder leaves the file at /workspaces/civiform/server/, so move it to the home directory of your codespace with `mv server/test_flight.jfr ~/`
  1. Then copy it back to your local machine by running this from your local using the GitHub CLI: `gh cs cp -e 'remote:test_flight.jfr' ~/Desktop`

More on understanding the profiler report is [here](https://bell-sw.com/announcements/2020/07/22/Hunting-down-code-hotspots-with-JDK-Flight-Recorder/).

## Using VisualVM to view JVM data in real time
[VisualVM](https://visualvm.github.io/) is a tool that can greatly help debug sticky issues going on with the JVM. [This PR](https://github.com/civiform/civiform/pull/10377) adds the necessary hooks to turn on the JMX connection that VisualVM uses. Note that these flags are configured only for local use, and should never be enabled in production.

Run `bin/run-dev` or `bin/run-dev --prod`. Port 50000 is the port used to communicate between VisualVM and the JVM. Once the server is up and running, open VisualVM.

First, go to Tool -> Plugins -> Available Plugins and choose the `Threads Inspector` plugin. This will let you look at stack traces of threads as they are running. There is also a `Visual GC` plugin, but I've never been able to get it to work. There are others here that could be useful.

Then, right click `Local` and choose `Add JMX Connection...`

![image](https://github.com/user-attachments/assets/b781eabc-516c-42e6-acd7-015710b2dc2f)

For `Connection`, use `localhost:50000`. Leave all the other options as default.

![image](https://github.com/user-attachments/assets/61f7a3b6-7c4d-408c-af81-f6d4f7ce66b8)

If the server is not yet running, you will see it greyed out.

![image](https://github.com/user-attachments/assets/629a0562-88b2-4666-bdfe-d9e7fc032469)

When the server is started, after a time, it will detect it and automatically light up with a particular name. Note that if you're impatient, you can right click, uncheck `Connect Automatically`, then choose `Connect`. When connected to a dev instance, it will be called `sbt-launch.jar` and for prod, `play.core.server.ProdServerStart`.

![image](https://github.com/user-attachments/assets/c4a6b880-3492-4079-9511-d33cff55f4a7)
![image](https://github.com/user-attachments/assets/2a64e6b6-fb02-4fc3-9546-0e226e788024)

Double click that item and it will show you an overview of the server.

![image](https://github.com/user-attachments/assets/1c463d23-6732-45f6-87d4-717a3fa358c1)

In the `Monitor` tab, you can see a live view of CPU usage, heap/metaspace, loaded classes, and threads. You can also perform a garbage collection on demand, or save a heap dump.

![image](https://github.com/user-attachments/assets/1038bbd2-bc7c-4e32-834c-ad45cad5c591)

To save a heap dump, save it to `/usr/src/server/<file>` so that it gets saved to the `server` folder outside of the container.

![image](https://github.com/user-attachments/assets/1b00c1a4-d404-4c7a-8dd6-11b2eb42a5d2)

The `Threads` tab will show all of the running threads, and the state they have been in over time. With the `Threads Inspector` plugin, you can see the stack trace of what the threads were most currently running. You can also click the `Thread Dump` button to get a dump of the stack trace of what all threads are doing.

![image](https://github.com/user-attachments/assets/02b6a542-7c24-4408-a182-53a228ebe0a4)

In the `Sampler` tab, you can look live at what is eating up the most CPU or memory.

![image](https://github.com/user-attachments/assets/7fe6388f-5101-4186-919a-236da83e18b3)

At any time, by right clicking on the process in the left nav, you can take an `Application Snapshot` to inspect later. You can also start Java Flight Recorder from here (instead of the process in the previous section), take a JFR dump of the trace collected to date (again, save it to `/usr/src/server` so you can access it outside the container), or stop JFR.

![image](https://github.com/user-attachments/assets/7ece0de1-cc6a-4339-abae-d7ad07335c18)
![image](https://github.com/user-attachments/assets/d543aca6-c868-48be-9a0c-8e580b23abc9)

You can open both heap dumps and JFR traces in this application. Go to File -> Load and choose those files you saved.

A JFR trace will have a bunch of tabs at the bottom in order to analyze different aspects.

![image](https://github.com/user-attachments/assets/c36358e0-e25d-4635-bf3d-3a6ad584e1e2)

However, [JDK Mission Control](https://www.oracle.com/java/technologies/jdk-mission-control.html) is generally a better tool for analyzing JFR traces.

A heap dump has a bunch of good information in it. Primarily, you'll want to hit the `Compute Retained Sizes` button in order to see what is dominating the usage of the heap.

![image](https://github.com/user-attachments/assets/a940409d-3e4b-4aee-8a0b-bf0dc1bbc95d)

However, [Eclipse Memory Analyzer](https://eclipse.dev/mat/) is generally a better tool for analyzing these.
