Once you've installed the client into a directory you need to run agent on the JVM that you want to profile. You can then either use the Gui Client or the Commandline Client in order to view the output of the profiler.

### The Agent

To run the jvmti agent:

```
java -agentpath:/path/to/location/liblagent.so <normal-java-commandline>
```

### The Gui Client

To start the Gui you use:

```
./gui
```

### The Commandline Client

See [How to use the Commandline Client](How to use the Commandline Client)