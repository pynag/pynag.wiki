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

# Examples

## Searching and printing objects
Listing all objects that have host_name=localhost:
<pre>
$ pynag list where host_name=localhost
object_type         shortname           filename            
--------------------------------------------------------------------------------
host                localhost           /etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/nagios.cfg/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/CUPS Queue Canon-iP2700-series/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/CPU load  /etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/Number of threads/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/CUPS Queue 2h-mid-lj9500-litur/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/CUPS Queue Canon-iP2600-series/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/CUPS Queue HP-Color-LaserJet-3800/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/CUPS Queue HP-LaserJet-4300/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/fs_/      /etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/Disk IO SUMMARY/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/Kernel Context Switches/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/Kernel Major Page Faults/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/Kernel Process Creations/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/CPU utilization/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/Memory used/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/Mount options of //etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/http://localhost/test/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/Postfix Queue/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/TCP Connections/etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/Uptime    /etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
service             localhost/Check_MK  /etc/nagios3/conf.d/check_mk/check_mk_objects.cfg
----------22 objects matches search condition-----------------------------------
</pre>

By default the following attributes are printed: object_type,shortname, filename.

If you want more control over what attributes are printed, you specify them before the where statement like so:
<pre>
# pynag list host_name service_description where object_type=service and host_name=remotehost.example.com and register=1

host_name            service_description 
--------------------------------------------------------------------------------
remotehost.example.com Ping                
remotehost.example.com Disk Usage          
remotehost.example.com Load                
remotehost.example.com Uptime              
remotehost.example.com Running Processes   
remotehost.example.com Time                
remotehost.example.com Process crond       
remotehost.example.com SSH Connectivity    
remotehost.example.com Swap Usage          
remotehost.example.com CPU Utilization     
----------10 objects matches search condition-----------------------------------
</pre>

Get effective command line for all services on remotehost.example.com:
<pre>
# pynag list effective_command_line where object_type=service and host_name=remotehost.example.com and register=1
effective_command_line
--------------------------------------------------------------------------------
/usr/lib/nagios/plugins/check_ping -H 127.0.0.1 -w '100.0,20%' -c '500.0,40%'
/usr/lib/nagios/plugins/check_disks.pl -H 127.0.0.1  -v        
/usr/lib/nagios/plugins/check_nrpe -H 127.0.0.1 -c check_load -a '15,15,15' '30,30,30'
/usr/lib/nagios/plugins/check_uptime.sh -H 127.0.0.1
/usr/lib/nagios/plugins/check_nrpe -H 127.0.0.1 -c check_total_procs -a '500' '1000'
/usr/lib/nagios/plugins/check_time.sh -H 127.0.0.1 -w 60 -c 86400
/usr/lib/nagios/plugins/check_nrpe -u -H 127.0.0.1 -c check_procs -a 1: :10 crond
echo ok | perfdata=1
/usr/lib/nagios/plugins/check_nrpe -u -H 127.0.0.1 -c check_swap -a 50 20
/usr/lib/nagios/plugins/check_nrpe -H 127.0.0.1 -c check_cpu
----------10 objects matches search condition-----------------------------------
</pre>

Print full configuration of all your objects:
<pre>
# pynag list --print
</pre>

## Updating objects

Rename a host to something else:
<pre>
pynag update set host_name=new_host_name where host_name=old_host_name and object_type=host
</pre>

Rename a host and all its services:
<pre>
pynag update set host_name=new_host_name where host_name=old_host_name
</pre>

## Creating new objects
<pre>
$ pynag add service use=generic-service host_name=remotehost.example.com service_description=http check_command=check_http 
Object saved to /etc/nagios3/pynag/services/remotehost.example.com/http.cfg
</pre>
By default pynag add will try to put services next to their host definitions. If you want to control where new objects are created use the _--filename_ attribute.

## Editing nagios.cfg
<pre>
# pynag config --set event_broker_options=1
# pynag config --get event_broker_options
</pre>


## Getting status information with mk livestatus
pynag has a wrappera around mk livestatus so if you have livestatus broker module installed you can query livestatus directly from pynag.

<pre>
$ pynag livestatus --get services --filter "host_name = remotehost.example.com" --columns "state host_name service_description" --limit 2
state                host_name            service_description 
--------------------------------------------------------------------------------
0                    remotehost.example.com Uptime              
0                    remotehost.example.com Time                
----------2 objects matches search condition------------------------------------
</pre>

If you already have a livestatus query string handy that you want to test from the commandline you can specify them directly as arguments:

<pre>
 pynag livestatus "GET services" "Filter: host_name = remotehost.example.com" "Columns: state host_name service_description" "Limit: 2"
</pre>



# WHERE Statements
Some Subcommands use WHERE statements to filter which objects to work with.  Where has
certain similarity with SQL syntax.

Syntax:

    WHERE <attr=value> [AND attr=value] [OR attr=value] [another where statement]

where "attr" is any nagios attribute (i.e. host_name or service_description).

Example:

    pynag list WHERE host_name=localhost and object_type=service
    pynag list WHERE object_type=host or object_type=service

Any search attributes have the same syntax as the pynag filter. For example these work just fine:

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
