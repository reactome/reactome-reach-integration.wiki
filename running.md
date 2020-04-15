# Running REACH

## Process Server

Start the processor server in the directory REACH was cloned in step 1.

```sh
sbt 'run-main org.clulab.processors.server.ProcessorServer'
```

After a few seconds, look for the following "Remoting now listens on address:" line. At this point the processor server is fully up and running.

```
[INFO] [04/14/2020 18:21:40.417] [run-main-0] [akka.remote.Remoting] Remoting now listens on addresses: [akka.tcp://procServer@127.0.0.1:2552]
```

## CLI Process

To process any papers in the `$rootDir/papers` directory, start the CLI process.

```sh
sbt 'run-main org.clulab.reach.RunReachCLI'
```

## API Process

To start the internal web server on http://localhost:8080, start the API process.

```sh
sbt 'run-main org.clulab.reach.export.server.ApiServer'
```

![REACH internal web server](./reach-web-server.png)

