# Chipster command line client

**Not yet released!**

Chipster bundles analysis tools and visualisations and therefore a graphical user interface is an obvious choice. However, sometimes it's easier to work on the comand line, for example when you
* want to automate analysis steps with shell scripts
* have big data files on a server to which you only have a command line access
* want to produce Chipster sessions in your custom data pipeline
* have a pile of chipster sessions and want to extract what tools were run in them and with what parameters

Chipster command line client is tested only with Linux and OS X. For the time being, it should be considered experimental, so make sure you have good backups of your data. If you encounter any problems with the command line client, please let us know.

Let's start by donwloading the startup script. You have to do this only once.

    wget http://chipster.csc.fi/chipster-cli.bash

Run it.

    bash chipster-cli.bash 

Programs help text is printed:
```
    usage: Chipster command line client
       [-h] [-c CONFIG] [-u USERNAME] [-p PASSWORD] [-W WORKING-COPY] [-v] [-q] [-y]
       {list,view,print,history,rename,delete,import,export,tools,tool,run,save-workflow,run-workflow,open-session,save-session,clear-session,list-sessions,delete-session,interactive,exit,quit}
       ...

    optional arguments:
  -h, --help             show this help message and exit
  -c CONFIG, --config CONFIG
                         chipster client configuration file
  -u USERNAME, --username USERNAME
                         chipster username
  -p PASSWORD, --password PASSWORD
                         chipster password
  -W WORKING-COPY, --working-copy WORKING-COPY
                         name of the working copy session, either zip or cloud session
  -v, --verbose          more verbose output
  -q, --quiet            uppress status messages and print only requested data
  -y, --yaml             output in yaml format for programmatical access

    commands:
  {list,view,print,history,rename,delete,import,export,tools,tool,run,save-workflow,run-workflow,open-session,save-session,clear-session,list-sessions,delete-session,interactive,exit,quit}
    list                 list datasets
    view                 view dataset details
    print                output dataset contents
    history              view history, set verbose to view also source codes
    rename               rename dataset
    delete               delete dataset
    import               import file
    export               export dataset to file
    tools                list tools, search term is optional
    tool                 show tool details
    run                  run tool
    save-workflow        save workflow
    run-workflow         run workflow
    open-session         open zip session or cloud session
    save-session         save zip session or cloud session
    clear-session        delete all datasets of the working copy session
    list-sessions        list cloud sessions
    delete-session       delete cloud session
    interactive          enter interactive mode
    exit (quit)          quit interactive mode

    use 'COMMAND -h' to show command arguments
```
We don't have to care about config file, because it is already set by the startup script. Client needs your username and password to connect ot Chipster server. You could give those as command line arguments, but it's better idea to save those in file. Use your favorite editor to create a file like this:
```
--username
YOUR_USERNAME
--password
YOUR_PASSWORD
```
For example, using `nano`:

    nano credentials

Type in content. Press `Ctrl-o` and `Enter` to save and `Ctrl-x` to quit.

Now let's start Chipster in interactive mode using the credentials file. It takes a few seconds to connect. If you want to see how connecting is proggressing, enable also `--verbose` option.

    bash chipster-cli.bash @credentials --verbose interactive

```
Connecting to broker at chipster.csc.fi... ok
Fetching analysis descriptions... ok
Chipster command line client in interactive mode, type '-h' for help or 'exit' to quit
>>>
```




