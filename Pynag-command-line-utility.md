# About
pynag comes with a small command-line utility that exposes much of the python api to the command line.

<pre>
Available subcommands:
  list          List hosts, services, etc.
  update        Update hosts, services, etc.
  add           Create a new host, service, etc.
  copy          Copy a current host, service, etc.
  delete        Delete a host, service, etc.
  execute       Execute a check command for host or service
  config        View or edit values in your nagios.cfg
  acknowledge   Acknowledge host/service problems
  livestatus    Make queries to MK Livestatus
  version       Output version information and exit
</pre>

# Where Statements
WHERE statements
       Some Subcommands use WHERE statements to filter which objects to work with.  Where has
       certain similarity with SQL syntax.

       Syntax:

               WHERE <attr=value> [AND attr=value] [OR attr=value] [another where statement]

       where "attr" is any nagios attribute (i.e. host_name or service_description).

       Example:

               pynag list WHERE host_name=localhost and object_type=service
               pynag list WHERE object_type=host or object_type=service

       Any search attributes have the same syntax as the pynag filter. For example these work
       just fine:

               pynag list WHERE host_name__contains=production
               pynag list WHERE host_name__startswith=prod
               pynag list WHERE host_name__notcontains=test
               pynag list host_name address WHERE address__exists=True
               pynag list host_name WHERE register__isnot=0

       The pynag filter supports few parameters that are not just attributes. Example:

               filename                 -- The filename which the object belongs to
               id                       -- pynag unique identifier for the object
               effective_command_line   -- command which nagios will execute

       Of course these can be combined with the pynag filter syntax:

               pynag list where filename__startswith=/etc/nagios/conf.d/
               pynag list host_name service_description effective_command_line

       For detailed description of the filter see pydoc for pynag.Model.ObjectDefintion.filter()


# Writing scripts around pynag command line utility
If for some reason python does not strike your fancy, you can script around some of pynag's functionality with the command line utility.

Some handy options for scripts (available as of version 0.4.9):
<pre>
--seperator='|' # Any columns displayed will be seperated by this
--width=0 # Dont use fixed column width
--quiet   # Dont print any headers, etc
--force   # Dont ask for any confirmation when writing changes (dangerous)
</pre>

## Examples

<pre>
# pynag list object_type shortname where host_name=localhost --width 0 --seperator ';' --quiet 
host;localhost
service;localhost/nagios.cfg
service;localhost/CUPS Queue Canon-iP2700-series
service;localhost/CPU load
service;localhost/Number of threads
service;localhost/CUPS Queue 2h-mid-lj9500-litur
service;localhost/CUPS Queue Canon-iP2600-series
service;localhost/CUPS Queue HP-Color-LaserJet-3800
service;localhost/CUPS Queue HP-LaserJet-4300
service;localhost/fs_/
service;localhost/Disk IO SUMMARY
service;localhost/Kernel Context Switches
service;localhost/Kernel Major Page Faults
service;localhost/Kernel Process Creations
service;localhost/CPU utilization
service;localhost/Memory used
service;localhost/Mount options of /
service;localhost/http://localhost/test
service;localhost/Postfix Queue
service;localhost/TCP Connections
service;localhost/Uptime
service;localhost/Check_MK
</pre>

