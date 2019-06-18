The software is structured as follows:

**data**: contest related files 

**data/Contest-\<name>**: this folder contains information of an specific contest. 

**data/Contest-\<name>/Backup**: A backup file will be generated when a tournament is completed if the property "contest_mode" was set to 1 (competition). This backup file is enough to recovery the whole history of tournaments in this contest.

**data/Contest-\<name>/compiled**: this temporary contains the compiled resources (.class for Java or .so for C/C++).

**data/Contest-\<name>/cpp**: JNI implementation to support C++ code.

**data/Contest-\<name>/Log**: it may be implemented in future.

**data/Contest-\<name>/MOs**: Competitor's source code. 

**data/Contest-\<name>/Report**: report files contain a summary of the competitors' ranking. 

**data/Contest-\<name>/competitors**: list of competitors.

**app**: application related files

**app/cpp**: JNI implementation to support C++ code. This content is copied to data/Contest-<name>/cpp folder when a new contest is created.

**app/examples**: examples to show how to implement a competitor strategy.

**app/compiler.properties**: GNU/Linux or Windows platform have specific flags that needs to be set to C++ compiler in order to compile the library (.so/.dll) which supports the C++ competitors' source code.

**app/config**: This is the main configuration file. It contains the properties to identify the contest (contest_name), the contest mode (contest_mode), the nutrients distribution available in the contest (nutrients) and the wait time between battles in simulation view (pause_between_battles).

**app/log4j.xml**: Logging configuration
