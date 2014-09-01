# Chipster command line client

## Getting started

Chipster bundles analysis tools and visualisations and therefore a graphical user interface is an obvious choice. However, sometimes it's easier to work on the comand line, for example when you
* want to automate analysis steps with shell scripts
* have big data files on a server to which you only have a command line access
* want to produce Chipster sessions in your custom data pipeline
* have a pile of chipster sessions and want to extract what tools were run in them and with what parameters

Chipster command line client is tested only on Linux and OS X. For the time being, it should be considered experimental, so make sure you have good backups of your data. If you encounter any problems with the command line client, please let us know.

Let's start by donwloading the startup script. You have to do this only once.

    wget http://chipster.csc.fi/chipster-cli.bash

Run it.

    bash chipster-cli.bash 

Program's help text is printed.
```
usage: Chipster command line client
       [-h] [-c CONFIG] [-u USERNAME] [-p PASSWORD] [-W WORKING-COPY] [-v] [-q] [-y]
       {list-datasets,dataset,print,history,rename,delete,import,export,list-tools,tool,run,save-workflow,run-workflow,open-session,save-session,clear-session,list-sessions,delete-session,interactive,exit,quit}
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
  {list-datasets,dataset,print,history,rename,delete,import,export,list-tools,tool,run,save-workflow,run-workflow,open-session,save-session,clear-session,list-sessions,delete-session,interactive,exit,quit}
    list-datasets        list datasets
    dataset              view dataset details
    print                output dataset contents
    history              view history, set verbose to view also source codes
    rename               rename dataset
    delete               delete dataset
    import               import file
    export               export dataset to file
    list-tools           list tools, search term is optional
    tool                 show tool details, set verbose to view parameter help texts.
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
Client needs your username and password to connect to Chipster server. The help text above mentions also config file, but we don't have to care about it, because it is already set by the startup script. You could enter the username and password directly in command line arguments, but it's better idea to save those in a file. Use your favorite editor to create a file like this:
```
--username
YOUR_USERNAME
--password
YOUR_PASSWORD
```
For example, using `nano`:

    nano credentials

Type in content. Press `Ctrl-O` and `Enter` to save and `Ctrl-X` to quit.

Now, let's start Chipster in interactive mode using the credentials file. It takes a few seconds to connect. If you want to see how connecting is proggressing, enable also `--verbose` option.

    bash chipster-cli.bash @credentials --verbose interactive

```
Connecting to broker at chipster.csc.fi... ok
Fetching analysis descriptions... ok
Chipster command line client in interactive mode, type '-h' for help or 'exit' to quit
>>>
```
Like the message suggests, you can enter `-h` to see again the help message above. All commands are available both on command line and in the interactive mode. For example to list the available sessions on server, you can type the command in interactive mode:

    >>>list-sessions

Or directly on the command line (type `exit` to leave the interactive mode):

    bash chipster-cli.bash @credentials list-sessions

Both alternatives print the same list of example sessions.
```
Example sessions/
Example sessions/NGS
Example sessions/microarray
```
As mentioned earlier, it takes a few seconds for Chipster to start, but interactive mode needs to connect only once and is therefore faster to use. On the other hand, if you want pipe results to other programs, use command line version instead. From now on, this page will show only the command, like its used in interactive mode, but feel free to put `bash chipster-cli.bash @credentials` in front of each command to do the same on command line.

## Open session and inspect it

Let's open an example session. We have the put name in quotes, because there is a space character in it. The same command is used also for opening zip session files.

    open-session "Example sessions/NGS"

Command `list-datasets` prints the list of datasets in this session.
```
h1-hESC_RNAseq.fastq
per_base_sequence_content.png
per_base_quality.png
PrinseqReport-viewInExternalBrowser.html
GM12878_RNAseq.fastq
per_base_sequence_content.png
per_base_quality.png
trimmed.fastq
trimmed.fastq
insertions.bed
GM12878.bam
junctions.bed
GM12878.bam.bai
deletions.bed
insertions.bed
h1-hESC.bam
junctions.bed
h1-hESC.bam.bai
deletions.bed
de-genes-cufflinks.tsv
cufflinks-log.txt
de-isoforms-cufflinks.tsv
de-genes-cufflinks.bed
de-isoforms-cufflinks.bed
```
Command `dataset` shows more details about the dataset. You can also view the content of the dataset using command `print`.
```
>>>dataset de-isoforms-cufflinks.tsv
Dataset            de-isoforms-cufflinks.tsv
Date               2014-05-21T13:20:14.290+03:00
Size               3023 bytes
Notes              
Produced by tool   cuffdiff2.R
Using inputs       h1-hESC.bam GM12878.bam
Parameters         output.type=concise internalgtf=hg19 chr=chr1 fdr=0.05 mmread=no bias=no genome=hg19 

INPUT OF                                          OUTPUT DATASETS
SortTsv.java                                      sorted.tsv sorted.tsv

>>>print de-isoforms-cufflinks.tsv
chr	start	end	test_id	gene_id	symbol	locus	sample_1	sample_2	status	FPKM_1	FPKM_2	log2_FC	test_stat	p_value	q_value	significant
1	chr19	2476122	2478257	ENST00000215631	ENSG00000099860	GADD45B	chr19:2476122-2478257	q1	q2	OK	020971.3	Inf	NA	5e-05	0.00118333	yes
2	chr19	2754711	2783354	ENST00000221566	ENSG00000104969	SGTA	chr19:2754711-2783354	q1	q2	OK	06756.25	Inf	NA	5e-05	0.00118333	yes
...
```
## Running a tool

Next we are going to sort this file. Command `list-tools` prints all available tools, but often it is more practical to make the list shorter with a search term. For example, see what sort tools are available.
```
>>>list-tools sort
microarray          Utilities                               sort-samples.R                                    Sort samples                            
microarray          Utilities                               sort-genes.R                                      Sort genes                              
ngs                 Utilities                               samtools-sort-index-BAM.R                         Sort and index BAM                      
ngs                 Utilities                               samtools-convert-SAMtoBAM-sort-index.R            Convert SAM to BAM, sort and index      
ngs                 Utilities                               SortBed.java                                      Sort BED                                
ngs                 Utilities                               SortGtf.java                                      Sort GTF                                
ngs                 Utilities                               SortTsv.java                                      Sort TSV                                
ngs                 Utilities                               SortVcf.java                                      Sort VCF
```
Tool `SortTsv.java` is our choice because our file is a TSV file. To run the tool, we need to know about its parameters. Use --verbose option to see also help texts for each parameter.
```
>>>--verbose tool SortTsv.java
SortTsv.java                                      Utilities / Sort TSV                              

    Sort a TSV file by chromosome and start position.

PARAMETERS

column                        single selection, default               
    Chromosome column

    OPTION                                                      NAME
    first                                                       First
    second                                                      Second

    Select the column that contains chromosome information.
```
We need to know also how the `run` command is used.
```
>>>run -h
usage: run [-h] tool-id [--dataset [DATASET [DATASET ...]]] [--parameter [PARAMETER [PARAMETER ...]]]

positional arguments:
  tool-id

optional arguments:
  -h, --help             show this help message and exit
  --dataset [DATASET [DATASET ...]]
                         input dataset(s) for a tool
  --parameter [PARAMETER [PARAMETER ...]]
                         set parameters for a tool, e.g. parameter=VALUE
```
Now we know enough to actually run the tool. When the next command prompt `>>>` appears, the job is completed.
```
>>>run SortTsv.java --dataset de-isoforms-cufflinks.tsv --parameter column=second
Running....
>>>
```
## Save changes

Finally, we can export the file and save everything in a zip session.
```
>>>export sorted.tsv
>>>save-session tutorial.zip
>>>exit
```
Next time you start Chipster command line client in this same directory, it will continue where you left it. It saves its state in a file called `cli-working-copy.zip`. When you want to remove all datasets and start from the scratch again, use command `clear-session` or delete this file.

## Programmatical access and scripting
### Yaml output
The default output of the program is ment for humans and might be changed whenever we found out a better way to present that information. For scripts you should use output in yaml format, which presents the data itself and which we try to keep more stable.
```
bash chipster-cli.bash @credentials --yaml tool SortTsv.java
help: ''
description: Sort a TSV file by chromosome and start position.
name: Utilities / Sort TSV
tool: SortTsv.java
parameters:
- min: 0
  default: ''
  max: 1
  parameter: column
  description: Select the column that contains chromosome information.
  name: Chromosome column
  type: ENUM
  options:
  - name: First
    option: first
  - name: Second
    option: second
```
In command lines scripts, use [shyaml](https://github.com/0k/shyaml) to parse these yaml outputs. See its documentation for installation instructions.
### Example 1: Run SortBed.java tool for each BED file in a session
```
#!/bin/bash

# exit on error
set -e

if [[ -z $2 ]]
then 
    echo "usage: sort-bed.bash INPUT_SESSION.ZIP OUTPUT_SESSION.ZIP"
    exit 1
fi

echo "Opening session $1..."
bash chipster-cli.bash @credentials clear-session
bash chipster-cli.bash @credentials open-session $1

echo "Searching BED files..."
bash chipster-cli.bash @credentials --yaml list-datasets | shyaml get-values | grep ".bed" > datasets

while read dataset
do
    echo "Sorting $dataset..."

    # run sort tool
    bash chipster-cli.bash @credentials --quiet run SortBed.java --dataset $dataset

    # rename output
    filename=$(basename $dataset .bed)
    bash chipster-cli.bash @credentials rename sorted.bed $filename-sort.bed
done < datasets
rm datasets

echo "Saving session $2..."
bash chipster-cli.bash @credentials save-session $2

```
### Example 2: Iterate throught the list of all tools
```
#!/bin/bash

# exit on error
set -e

echo "Get a list of all tools..."

bash chipster-cli.bash @credentials --yaml list-tools > tools.yaml

rm -f tool-list

cat tools.yaml | shyaml keys | while read key
do
  cat tools.yaml | shyaml keys "$key" | while read category
  do
    cat tools.yaml | shyaml get-values-0 "$key.$category" | while read -r -d $'\0' tool
    do
      echo "$tool" | shyaml get-value tool >> tool-list
      echo "" >> tool-list
    done
  done
done

cat tool-list | sort | uniq
```
### Example 3: List all tools used in the session
```
#!/bin/bash

# exit on error
set -e

if [[ -z $1 ]]
then 
    echo "usage: extract-tools.bash INPUT_SESSION.ZIP"
    exit 1
fi

echo "Opening session $1..."
bash chipster-cli.bash @credentials clear
bash chipster-cli.bash @credentials open-session $1

echo "Listing datasets..."
bash chipster-cli.bash @credentials --yaml list-datasets | shyaml get-values > datasets

rm -f tools
while read dataset
do
    tool=$(bash chipster-cli.bash @credentials --yaml dataset $dataset | shyaml get-value tool)
    echo $tool >> tools
    echo "Dataset $dataset was produced by tool $tool"
done < datasets

echo "Sorted list of all tools:"
cat tools | sort | uniq

rm datasets tools
```
### Example 3.1: List all tools used in the session
The previous example is easy to understand, but it takes quite a while to run. If you think about abusing interactive mode to make it faster, here it is. However, the speed problem should really be fixed in the client itself to keep the scripts as clear as possible and not like this.
```
#!/bin/bash

# exit on error
set -e

if [[ -z $1 ]]
then 
    echo "usage: extract-tools2.bash INPUT_SESSION.ZIP"
    exit 1
fi

echo "Opening session..."
bash chipster-cli.bash @credentials clear
bash chipster-cli.bash @credentials open-session $1

echo "Listing datasets..."
bash chipster-cli.bash @credentials --yaml list-datasets | shyaml get-values > datasets

# this will be used to separate yaml outputs
echo "---" > yaml-delimiter

# prepare a list of commands
rm -f commands
echo "--quiet import yaml-delimiter" >> commands

while read dataset
do
    echo "--quiet print yaml-delimiter" >> commands
    echo "--yaml --quiet dataset $dataset" >> commands
done < datasets

echo "exit" >> commands

echo "Getting a list of tools..."
cat commands | bash chipster-cli.bash @credentials --yaml --quiet interactive > tool-yamls

# split the multi-document yaml to separate files
awk '/---/{n++}{print >"tool-" n ".yaml" }' tool-yamls

rm -f tools
for f in tool-*.yaml
do
    cat $f | shyaml get-value tool >> tools
    echo "" >> tools
done

echo "Sorted list of all tools:"
cat tools | sort | uniq

rm datasets commands tools yaml-delimiter tool-yamls tool-*.yaml
```