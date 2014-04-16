Here is a short glossary of terms used in the pynag source code. In general we try not to deviate from lingo that is used in the original nagios documentation.

* **object name**: When you see references to object name, it means the "name" attribute for the object. Often used for templating. Try to explicity call them object names, not just "name".

* **shortname**: contact_name for contacts, host_name for hosts, etc, are all called shortnames. We break this rule with services where host_name/service_description is the shortname for services. The general rule for it is ${OBJECTTYPE}_name.

* **nagios**: In the source code we use the term nagios for Nagios Core, Nagios XI and all its sister products (naemon, nagios3, nagios4, icinga, shinken, etc). When sending messages to the user and you want to be abstract it is ok to use "monitoring engine", but otherwise use the term nagios.

* **move**: Moving objects in the pynag.Model, means deleting it in one file and relocating it to another file

* **rename**: Renaming objects in pynag.Model means changing the shortname 