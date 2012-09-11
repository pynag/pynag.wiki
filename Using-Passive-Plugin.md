# Introduction

A usefull way when writing applications is to be able to send passive results to nagios on various aspects of your applications

*Currently only available in development tree*

# Example

```
#!/usr/bin/python

# Import some usefull stuff from the plugins module
from pynag.Plugins import OK, WARNING, CRITICAL, UNKNOWN, simple as nagplug

# Not a CLI plugin, thresholds not needed
np = nagplug(must_threshold=False)

# Fetch RSS Info
try:
    fetch_rss()
    np.add_message(OK, "Successfully fetched RSS stream in %.2f" % (rssfetchtime))
    np.add_perfdata('rss_loadtime', rssfetchtime, '', 4, 6)
except Exception, e:
    np.add_message(WARNING, "Fetching rss failed: %s" % (e))

# Post RSS Info to database
try:
    post_rss2db()
    np.add_message(OK, "Posted rss info to database")
except: Exception, e:
    np.add_message(CRITICAL, "Unable to post rss info to database: %s" % (e))

np.add_message(OK, "Total run time %.2f" % (runtime))
np.add_perfdata('total_runtime', runtime, '', 10, 12)

# NSCA can't handle multiline, use <BR>
# Note, set escape_html_tags=0 in the nagios cgi.cfg to use multiline
(code, message) = np.check_messages(joinallstr = "<BR>")

# Send results
np.send_nsca(code, message, "nagios.example.com", service='RSS Application')
```
