# Example usage of the Model module 

This module makes it easy to manipulate python objects (which are parsed by the Parsers.config module). All parsing is done directly from nagios configuration files. No database backend needed.

## Examples

### Print information on all hosts
Print out list of every host_name, with its associated contacts:
```
from pynag import Model

# Get all hosts
all_hosts = Model.Host.objects.all
for i in all_hosts:
  print i.host_name, i.contacts
```

### Create new service
Creating a new service is and saving to a specified file.
```
from pynag import Model

# Create service object
s = Model.Service()

# Select filename (optional)
s.set_filename('/etc/nagios/objects/megaservice.cfg')

# Set some attributes
s.notification_options = 'n'
s.use = 'generic-service'
s.service_description = 'foo'
s.host_name = 'foohost'

# Save
s.save()
```


### Delete service by service description
Let's say we do not want to monitor number of logged in users on any machine
```
from pynag import Model

# Find "Current Users" services and delete them
for service in Model.Service.objects.filter(service_description='Current Users'):
    service.delete()
```

### Update service based on partial check command
```
from pynag import Model

# Disable active checks for all NRPE based services
for service in Model.Service.objects.filter(check_command__startswith='check_nrpe'):
    service.active_checks_enabled = 0
    service.save()
```

### Update contactgroups for service
Set the same contactgroup for all services of one particular host:
```
from pynag import Model

services = Model.Service.objects.filter(host_name='examplehost')
for i in services:
  i.contact_groups = "mycontactgroup"
  i.save()
```