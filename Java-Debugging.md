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