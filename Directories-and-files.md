The software is structured as follows:

**data**: contest related files 

**data/Contest-<name>**: this folder contains information of specific contest. 

**data/Contest-<name>/Backup**: A backup file will be generated when a tournament is completed if the property "contest_mode" was set to 1 (competition). This backup file is enough to recovery the whole history of tournaments in this specific contest.

**data/Contest-<name>/compiled**: this temporary contains the compiled resources (.class for Java or .so for C/C++).

**data/Contest-<name>/cpp**: JNI implementation to support C++ code.

**data/Contest-<name>/Log**: it may be implemented in future.

**data/Contest-<name>/MOs**: Competitor's source code. 

**data/Contest-<name>/Report**: report files contain a summary of the competitors' ranking. 

**app**: application related files