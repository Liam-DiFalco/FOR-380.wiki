### Zip file format

There are two records

One being file record

another being directory record

Each directory entry describes a specific file that was compressed

Each file in the zip file will have its own directory entry

010 editor - in dirEntry and designature we can see the filename of the files inside

Each directory entry points to a corresponding record

Eg dirEntry0 points to record0 and so on

You can hide data between the record 