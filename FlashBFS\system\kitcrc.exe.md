``````````````shell
usage: kitcrc -g <kitfile> -n <name> -v <vers> [-e] [-R] [-U <pattern>] [dir]
              -c <kitfile|dir>
              -u <kitfile|dir> [-d] [dir]
              -r <kitfile|dir>
              -f <file>
              -k <file> <size> <crc>
              -p
              -i <configfile> [-s <serialno>]
              -m <path>
       -g   generate kit file as <name>
       -n   value of kit file NAME
       -v   value of kit file VERSION
       -e   mark all files as "undefined"
       -c   check kit file (or all .rev-files in <dir>) against file system
       -u   find unwanted files; not in <file> or in any .rev-file in <dir>
       -d   delete unwanted files
       -r   remove files pointed to by kit file (or all .rev-files in <dir>)
       -f   print single "FILE <file> <size> <crc>"
       -p   print flash components
       -k   check single <file> against given <size> and <crc>
<size> and <crc> handled as unsigned decimal
       -R   Output path relative current exec path (win32)
       -U   Undefine crc for files matching pattern, e.g. *.cfg,*.rev
       -I   Ignore files matching pattern, e.g. *.cmd,flash.exe
       -i   check that <configfile> is correct and is targeted at this camera
       -s   use <serialno> for checking file id instead of asking the system
       -m   use <path> as relative directory (for -c checks)
``````````````