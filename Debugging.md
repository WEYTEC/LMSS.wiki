LMSS logs its messages to syslog, on more recent distributions you can read your syslog with journalctl.

### Enable debugging
You may choose between 4 levels of verbosity with the command line switch `-vX` where X = [1 ... 4]. 
The default value is 2 and only errors are logged. 

So in order to enable a more verbose logging you may want to start lmss with `lmss -v3`.

