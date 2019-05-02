You can also use the ROXcomposer without the GUI, we provide a CLI that supports most of the API-endpoints of the composer. 

If you haven't installed the ROXcomposer yet please read the [installation](Installation) manual.

First of all we need to start up the `ROXconnector`: the API gateway we will use to control our services. So 
please navigate to the root of the extracted demo package and execute `./start_server.sh`.

After the server has started, we need services. The roxcomposer-demo package contains a couple of services you can use 
located at `cli/services`: 

## Start the ROXcomposer-CLI in the terminal:

```bash
cd cli && ./roxcomposer-cli.py
```

This will open an new terminal UI with two windows and a text input. The first window is for logging while the second is a command history.  
`help` will provide you with a list of available commands. ***TODO. REFERENCE COMMANDS***

## Start the demo services

The cli contains three windows: a log window, a command history and a command line:

![cli screenshot](https://github.com/droxit/roxcomposer/blob/master/doc/images/cli.png)

Use `start_service` to start our demo services: `html_generator`, `file_writer` and `image_adder`.

```bash
start_service file_writer
```

Afterwards use `services` to get an overview of the running services.
In addition to the ones you just started there will be a service running called `basic_reporting`.
This is an internal service to get monitoring information.

## Define a pipeline

Use the `set_pipeline` command to define a processing pipeline

```bash
set_pipeline p html_generator image_adder file_writer
```

`p` is the name of our pipeline followed by the services it consists of in the order they should process messages.

To check if the pipeline is created correctly, please type `pipelines`.

## Post a message

After setting up your pipeline you can post a message to it:

```
post_to_pipeline p Hello World!
```

The following will happen: `html_generator` will create a simple HTML document from your message and pass it on to 
`image_adder` which will add an image to that document. `file_writer` will commit the document to a file. You should now find a file named `roxcomposer_demo.html` in
the root of the demo folder.

Congratulations, you used your first ROXcomposer pipeline!

## Tracking message progress

When you used your first demo pipeline you might have noticed a short flicker inside the cli window. When you initiate a message from within the cli its progress is tracked
automatically in a small window. Since your first pipeline completes very fast the window was gone before you really saw it.

For demonstration purposes we included a delay service with the only purpose to delay messages for one second and then pass them on. We can use it to create a longer running pipeline:

```
set_pipeline p2 delay_service html_generator delay_service image_adder delay_service file_writer delay_service
```

After posting a message to `p2` you will see a progressbar (based on the number of services passed) and detailed log output from the message trace log.



### Using the roxcomposer-cli

Since writing curl requests can be quite cumbersome the roxcomposer package includes a cli shell that streamlines the process.

```bash
./roxcomposer-cli.py
```

This will open an new terminal UI with two windows and a text input. The first window is for logging while the second is a command history.  
`help` will provide you with a list of available commands. Most of them mimick the underlying REST API:

#### start\_service

Assuming you want to start a service with the following parmeters:

```json
{
  "classpath": "pack.services.MyService",
  "params": {
    "name": "AwesomeService",
    "ip": "127.0.0.1",
    "port": 5001,
    "the_answer": 42
  }
}
```

The package directory contains a services folder. If you write the above configuration into services/myservice.json you can easily start that service with the following call:

```bash
start_service myservice
```

The myservice argument refers to the file name - `myservice.json` - without the suffix. Please note that the service will be deployed under the name `AwesomeService` and not as `myservice`.

#### services

Lists the active services

#### set\_pipeline

This allows you to set a pipeline by naming it and listing the name's of the services it should contain:

```bash
set_pipeline pipe myservice myotherservice gotanotherone
```

Currently the cli does not support service parameters.

#### pipelines

List the defined pipelines.

#### post\_to\_pipeline

Post a message to a pipeline of your choice:

```bash
post_to_pipeline pipe "Hello world!"
```

#### shutdown\_service

Shutdown a service and set all pipelines to inactive if the service is part of their pipeline.

```bash
shutdown_service my_service.service
```

#### dump

Retrieve a dump of the running services and defined pipelines and write it into a file. If the filename is omitted a `dump.json` will be used.

```bash
dump dump.json
```

#### get\_msg\_history

Retrieve a message trace given a message id

```bash
get_msg_history 3af-3413fa-234faa-908a-394800
```

#### restore\_server

```command-line
restore_server /path/to/dump.json
```

#### restore\_pipeline

Load the pipelines configuration from (server) path and activate this.

```bash
restore_pipeline path_pipe
```

#### watch\_services

Starts a new log observation session for the provided services or adds them to an existing session. The cli manages the session in the background and regularly polls the
API for new log lines which will be written into the log window.

```bash
watch_services serv1 serv2 serv3
```

#### unwatch\_services

Remove watched services from the session.

```bash
unwatch_services serv2 serv3
```

#### watch\_pipelines

Starts a new log observation session for the provided pipelines or adds them to an existing session. The cli manages the session in the background and regularly polls the
API for new log lines which will be written into the log window.

```bash
watch_pipelines pipe1 pipe2 pipe3
```

#### unwatch\_pipelines

Remove watched pipelines from the session.

```bash
unwatch_pipelines pipe2 pipe3
```

#### reset\_watchers

This cleans up the log session - services are no longer watched.

```bash
reset_watchers
```