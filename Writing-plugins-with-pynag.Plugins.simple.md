*check_cpu.py*
```
#!/usr/bin/python
import os,sys

## This is for the custom nagios module
from pynag.Plugins import simple as Plugin


## Create the plugin option
np = Plugin()

## Add a command line argument
np.add_arg("l","load-file", "Enter a load average file", required=None)

## This starts the actual plugin activation
np.activate()

## Use a custom load average file, if specified to
## This is really only used for debugging purposes, and showing off the
## 'add_arg' method
if np['load-file']:
    load_file = np['load-file']
else:
    load_file = "/proc/loadavg"

## Little bit of error checking
if not os.path.isfile(load_file):
    np.nagios_exit(np.UNKNOWN, "Missing Load average file %s" % load_file)

## Get the check value
current_load = os.popen("cat %s" % load_file).readline().split()[0]

## Add the perdata
np.add_perfdata("1min", current_load)

## Do the check
np.check_range(current_load)
```

*Output*
```
drew examples # ./check_cpu.py 
Usage: check_cpu.py [options]

check_cpu.py: error: You must provide a WARNING and/or CRITICAL value
drew examples # ./check_cpu.py -h
Usage: check_cpu.py [options]

Options:
  -h, --help            show this help message and exit
  -l LOAD-FILE, --load-file=LOAD-FILE
                        Enter a load average file
  -v VERBOSE, --verbose=VERBOSE
                        Verbosity Level
  -H HOST, --host=HOST  Target Host
  -t TIMEOUT, --timeout=TIMEOUT
                        Connection Timeout
  -c CRITICAL, --critical=CRITICAL
                        Critical Threshhold
  -w WARNING, --warning=WARNING
                        Warn Threshhold
drew examples # ./check_cpu.py -w 3 -c 5
OK : 0.12 does not meet the range: 3 |1min=0.12
drew examples # ./check_cpu.py -w 3 -c 5 -l /tmp/loadavg 
WARNING : 5 meets the range: 3 |1min=5

```
