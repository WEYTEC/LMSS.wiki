

### Enable debugging
You may choose between 4 levels of verbosity with the command line switch `-vX` where X = [1 ... 4]. 
The default value is 2 and only errors are logged. 

So in order to enable a more verbose logging you may want to start lmss with `lmss -v3`.

### Where logs are written to
* level 1-3: syslog
* level 4: terminal (stdout)

LMSS logs written to syslog for levels 1 to 3 can be read on recent distributions with journalctl.

Level 4 is **very** verbose and therefor logs directly to the terminal its started in as it would clutter your syslog very fast.

