# Welcome to the PowerShellFileAnalysis wiki!

This is a project that I have started to help me do file analysis for file systems, this is an alternative to using proprietary tools that require sign up and don’t gather some relevant data such as directory depth and directory structure. It is early days at the moment and there are several scripts that do slightly different things. As my knowledge grows in PowerShell my aim is to consolidate this into a single multi-purpose script.

## Current scripts

1. File Breakdown- shows capacity of file system, percentage of files in three time frames, 1 week, 1 month, 1-6 months and 6+ months based on the following; last access, last written and created. It also shows the average file size and the largest file capacity. This is being actively developed, the other two will be folded into this one.
2. File information- Long, this provides the total used capacity of the file system, total files, total folders and max path length. It is designed to read a text file with the list of shares on each line so multiple disks and shares can be scanned. It also outputs the findings into a text file. 
3. File information- Short, this does the same as the long version but only shows the total amount of files. I’ve done this as the long version has to scan the file system twice.


## Future changes

* Average file size -done
* Max file size -done
* Break down of files by extension- done
* Break down of capacity by extension