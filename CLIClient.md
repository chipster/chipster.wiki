# Chipster command line client

**Not yet released!**

Chipster bundles analysis tools and visualisations and therefore a graphical user interface is an obvious choice. However, sometimes it's easier to work on the comand line, for example when you
* want to automate analysis steps with shell scripts
* have big data files on a server to which you only have a command line access
* want to produce Chipster sessions in your custom data pipeline
* have a pile of chipster sessions and want to extract what tools were run in them and with what parameters

For the time being, Chipster command line client should be considered experimental. So make sure you have good backups of your data. If you encounter any problems with the command line client, please let us know.

Let's start by donwloading the startup script.
`
[ ]$ wget http://chipster.csc.fi/chipster-cli.bash
--2014-08-07 12:59:37--  http://vm0180.kaj.pouta.csc.fi:8081/chipster-cli.bash
Resolving vm0180.kaj.pouta.csc.fi... 86.50.168.180
Connecting to vm0180.kaj.pouta.csc.fi|86.50.168.180|:8081... connected.
HTTP request sent, awaiting response... 200 OK
Length: 451
Saving to: `chipster-cli.bash'

100%[===========================================================================>] 451         --.-K/s   in 0s      

2014-08-07 12:59:37 (27,9 MB/s) - `chipster-cli.bash' saved [451/451]
`