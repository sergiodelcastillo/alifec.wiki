The software is structured as follows:

**data**: contest related files 

**data/Contest-<name>**: this folder contains information of specific contest. 

**data/Contest-<name>/Backup**: if the property "contest_mode" was set to 1 (competition) then after every tournament a backup file will be generated. This backup file is enough to recovery the whole history of tournaments in this specific contest.

**data/Contest-<name>/compiled**: this temporary contains the compiled resources (.class for Java or .so for C/C++).

**data/Contest-<name>/cpp**: contest folder

**data/Contest-<name>/Log**: contest folder

**data/Contest-<name>/MOs**: contest folder

**data/Contest-<name>/Report**: contest folder

**app**: application related files