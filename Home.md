# FW1-LOGGRABBER

* [NAME](#NAME)
* [SYNOPSIS](#SYNOPSIS)
* [DESCRIPTION](#DESCRIPTION)
* [SOURCE CODE](#SOURCE CODE)
* [INSTALLATION](#INSTALLATION)
* [ENVIRONMENT VARIABLES](#ENVIRONMENT VARIABLES)
* [OPTIONS](#OPTIONS)
* [LEA CONFIGURATION FILE](#LEA CONFIGURATION FILE)
* [CONFIGURATION FILE](#CONFIGURATION FILE)
* [CONFIGURE FW-1](#CONFIGURE FW-1)
* [FILTERING](#FILTERING)
* [FILES](#FILES)
* [AUTHORS](#AUTHORS)
* [BUGS](#BUGS)
* [COPYRIGHT](#COPYRIGHT)
* [CREDITS](#CREDITS)

* * *

## NAME
<a name="NAME"></a>

fw1-loggrabber
&minus; a command line LEA-client for Checkpoint
Firewall-1

## SYNOPSIS
<a name="SYNOPSIS"></a>

**fw1-loggrabber
[--options]**

## DESCRIPTION
<a name="DESCRIPTION"></a>

**fw1-loggrabber**
is a commandline LEA client is a command-line LEA-client for
Checkpoint FW-1. Using this tool, it&rsquo;s possible to get
FW-1 logging data from remote using Checkpoints proprietary
LEA protocol, which is a part of their OPSEC API.

## SOURCE CODE
<a name="SOURCE CODE"></a>

The source code
of **fw1-loggrabber** is available on both:

https://github.com/certego/fw1-loggrabber
(v2.0) 

http://sourceforge.net/projects/fw1-loggrabber (v1.11)

## INSTALLATION
<a name="INSTALLATION"></a>

Beginning with
v2.0, **fw1-loggrabber** includes a Makefile in order to
build and install from source code on the Linux platform.
You should first modify the settings inside Makefile
according to your environment. By default, the script
installs **fw1-loggrabber** to /usr/local/fw1-loggrabber.
The install script also prompts you for adding two
environment variables to your shell configuration file which
will be explained in the following section.

## ENVIRONMENT VARIABLES
<a name="ENVIRONMENT VARIABLES"></a>

**fw1-loggrabber**
makes use of two environment variables, which should be
defined in the shell configuration file:

LOGGRABBER_CONFIG_PATH:
this variable defines a directory where
**fw1-loggrabber** searches its configuration files
(fw1-loggrabber.conf, lea.conf). If this variable is not
defined, **fw1-loggrabber** looks in the current
directory for these configuration files.

LOGGRABBER_TEMP_PATH:
this variable defines a directory where
**fw1-loggrabber** stores temporary files. If this
variable is not defined, **fw1-loggrabber** stores these
files in the current directory.

## OPTIONS
<a name="OPTIONS"></a>

In the
following lines, all available command line options are
described in detail. Most of the options can also be
configured using the configuration file
**fw1-loggrabber.conf** (see **--configfile** option
to use a different configuration file). The precedence of
given options is as follows: commandline, configuration
file, default value. E.g. if you set the resolve-mode to be
used in the configuration file, this can be overwritten by
commandline option **--noresolve**. Only if an option
isn&rsquo;t set neither on commandline nor in the
configuration file, the default value will be used.

**-f &lt;logfilename|pattern|ALL&gt;, --logfile
&lt;logfilename|pattern&gt;**

With these parameters, the name
of the FW-1 logfile to be read, can be specified. This can
be either done exactly or using only a part of the filename.
If no exact match can be found in the list of logfiles
returned by the FW-1 management station, all logfiles which
contain the specified string are processed. A special case
is the usage of **ALL** instead of a logfile name or
pattern. In that case all logfiles that are available on the
management station, will be processed. If this parameter is
omitted, only the default logfile fw.log will be processed.
E.g.

--logfile
2003-03-27_213652.log 

--logfile 2003-03

The first
example display the logfile 2003-03-27_213652.log, the
second one processes all logfiles which contain 2003-03 in
their filename.

**-c &lt;configfilename&gt;,
--configfile &lt;configfilename&gt;**

These options allow to specify
a non-default configuration file, in which most of the
commandline options can be configured as well as other
options, which are not available as commandline parameters.
If this parameter is omitted, the file
**fw1-loggrabber.conf** in the current directory will be
used. See below for a description of all available
configuration file options.

**-l
&lt;leaconfigfilename&gt;, --leaconfigfile
&lt;leaconfigfilename&gt;**

Using one of these options,
it&rsquo;s possible to use a non-default LEA configuration
file. In this file, all connection parameters such as FW-1
server, port, authentication method as well as sic names
have to be configured. That&rsquo;s the usual configuration
procedure for OPSEC applications. If this parameter is
omitted, the file **lea.conf** in the current directory
will be used. See below for a description of all available
LEA configuration file options.

**--resolve**

Using the **--resolve**
option, IP addresses will be resolved to names using FW-1
name resolving behaviour. This resolving mechanism will not
cause the machine running **fw1-loggrabber** to initiate
DNS requests, but the name resolution will be done directly
on the FW-1 machine. Enabled name resolution is also the
default behaviour of **fw1-loggrabber**.

**--noresolve**

In contrast to
**--resolve**, the option **--no-resolve** will cause
IP addresses to be displayed in log output instead of
names.

**--showfiles**

The option **--showfiles**
can be used to simply show the available logfiles on the
FW-1 management station. After the names of the logfiles
have been displayed, **fw1-loggrabber** quits.

**--showlogs**

The default behaviour of
**fw1-loggrabber** is to display the content of the
logfiles and not just their names. This can be explicitely
specified using the **--showlogs** option.

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="11%"></td>
<td width="9%">

**--2000**
</td>
<td width="2%"></td>
<td width="78%">

The option **--2000** has to be used if you want to
connect to CP FW-1 4.1 (2000) firewalls. You have to
consider, that some options are not available for non-NG
firewalls. These include **--auth**, **--showfiles**,
**--auditlog** and some other options.
</td></tr>
<tr valign="top" align="left">
<td width="11%"></td>
<td width="9%">

**--ng**
</td>
<td width="2%"></td>
<td width="78%">

The default FW-1 version, for which this tool is being
developed, is CP FW-1 5.0 (NG), which is the default
version, is no version is explicitely specified.
</td></tr>
</table>

**--online**

Using online mode,
**fw1-loggrabber** starts output of logging data at the
end of the specified logfile (or fw.log if no logfilename
has been specified). All future log entries will be
displayed. If you use **--logfile** to specify another
logfile to be processed, you have to consider that no data
will be shown, if the file isn&rsquo;t active anymore. This
mode is mainly used for continuously processing FW-1 log
data and continues to display log entries also after
scheduled and manual log switches.

**--no-online**

In contrast to online mode,
**fw1-loggrabber** quits after having displayed the last
log entry, when running in offline mode. This is the default
behaviour and is mainly used for analysis of historic log
data.

**--auditlog**

Using the audit mode, content
of the audit logfile (fw.adtlog) can be displayed. This
includes administrator actions and uses different fields
than normal log data.

**--normallog**

The default mode of
**fw1-loggrabber** processes normal FW-1 logfiles. In
contrast to the **--auditlog** option, no admistration
actions are displayed in this mode, but all regular log
data.

**--filter
&ldquo;&lt;filterexpression1&gt;[;&lt;filterexpression2&gt;]&rdquo;**

Using one or multiple
**--filter** options, you are able to filter log entries
in order to see only entries which match your filter rules.
You can specify multiple filter rules using multiple
**--filter** options. All filter rules are related by OR,
i.e. if you specify multiple rules, a log entry will be
displayed if one of the rules matches. Within one filter
rule, you can specify multiple arguments. All of these
arguments are related by AND, i.e. a single filter rule only
matches a given log entry if the log entry is matched by all
arguments. A more detailed description of filter rules you
can find below in a separate chapter about filtering which
also provides various examples.

**--debuglevel
&lt;0-3&gt;**

Sets the debuglevel to the
specified value. A debuglevel of 0 means no output of debug
informations. Further debuglevels will cause output of
program specific as well as OPSEC specific debug
informations.

<table width="100%" border="0" rules="none" frame="void"
       cellspacing="0" cellpadding="0">
<tr valign="top" align="left">
<td width="11%"></td>
<td width="9%">

**--help**
</td>
<td width="2%"></td>
<td width="78%">

Use **--help** to display basic help and usage
information. For further help, please refer to the man
page.
 </td></tr>
</table>

## LEA CONFIGURATION FILE
<a name="LEA CONFIGURATION FILE"></a>

Starting with
version 1.11, **fw1-loggrabber** uses the default
connection configuration procedure for OPSEC applications.
This includes server, port and authentication settings. From
now on, all this parameters can only be configured using the
configuration file **lea.conf** (see
**--leaconfigfile** option to use a different LEA
configuration file) and not using the command-line as
before. **

lea_server ip &lt;IP address&gt;**

This parameter specifies the IP
address of the FW1 management station, to which
**fw1-loggrabber** should connect to.

**lea_server port &lt;port
number&gt;**

The port on the FW1 management
station, to which **fw1-loggrabber** should connect to,
can be specified using this option. If you want to use
authenticated connections to your firewall, you have to use
**lea_server auth_port** instead.

**lea_server auth_port
&lt;port number&gt;**

In contrast to the previous
option, this one has to be used for specifying the port to
be used for authenticated connection to your FW1 management
station.

**lea_server auth_type
&lt;authentication mechanism&gt;**

If you want to use
authenticated connections to your FW1 management station,
you can use this parameter to specify the authentication
mechnismn to be used. If this parameter is omitted,
**fw1-loggrabber** defaults to **sslca**. Supported
values in this field are: sslca, sslca_clear, sslca_comp,
sslca_rc4, sslca_rc4_comp, asym_sslca, asym_sslca_comp,
asym_sslca_rc4, asym_sslca_rc4_comp, ssl, ssl_opsec,
ssl_clear, ssl_clear_opsec, fwn1 and auth_opsec.

**opsec_sslca_file
&lt;p12-file&gt;**

When using authenticated
connections, this parameter has to be used in order to
specify the location of the PKCS#12 certificate.

**opsec_sic_name &lt;SIC name
of LEA-client&gt;**

This parameter is also only
necessary when using authenticated connections. In that case
the SIC name of the LEA-client has to be specified using
this parameter.

**lea_server
opsec_entity_sic_name &lt;SIC name of LEA-server&gt;**

Similar to
**opsec_sic_name** you have to specify the SIC name of
your FW1 management station using this parameter when using
authenticated connections..

## CONFIGURATION FILE
<a name="CONFIGURATION FILE"></a>

This paragraph
deals with the options that can be set within the
configuration file. The default configuration file is
**fw1-loggrabber.conf** which should be in the current
directory. (see **--configfile** option to use a
different configuration file). The precedence of given
options is as follows: commandline, configuration file,
default value. E.g. if you set the resolve-mode to be used
in the configuration file, this can be overwritten by
commandline option **--noresolve**. Only if an option
isn&rsquo;t set neither on commandline nor in the
configuration file, the default value will be used. **

DEBUG_LEVEL=&lt;0-3&gt;**

Sets the debuglevel to the
specified value. A debuglevel of 0 means no output of debug
informations. Further debuglevels will cause output of
program specific as well as OPSEC specific debug
informations. This parameter can be overwritten by
**--debug-level** command-line option.

**FW1_LOGFILE=&lt;Name of
FW1-Logfilename&gt;**

With this parameter, the name
of the FW-1 logfile to be read, can be specified. This can
be either done exactly or using only a part of the filename.
If no exact match can be found in the list of logfiles
returned by the FW-1 management station, all logfiles which
contain the specified string are processed. If this
parameter is omitted, the default logfile fw.log will be
processed. The correspondent command-line parameter is
**--logfile**.

**FW1_OUTPUT=&lt;files|logs&gt;**

This parameter simply specifies
whether **fw1-loggrabber** should only display the
available logfiles (files) on the FW-1 server or display the
content of the logfiles (logs). The correspondent
command-line parameters are **--showfiles** and
**--showlogs**.

**FW1_TYPE=&lt;ng|2000&gt;**

Using this parameter you can
choose to which version of FW-1 to connect to. For
Checkpoint FW-1 5.0 (NG) you have to specify NG and for
Checkpoint FW-1 4.1 (2000) you have to specify 2000. The
correspondent command-line parameters are **--2000** and
**--ng**.

**FW1_MODE=&lt;audit|normal&gt;**

This parameter enables you to
specify whether to display audit logs which contain
administrative actions of normal security logs, which
contain data about dropped and accepted connections. The
correspondent command-line parameters are **--auditlog**
and **--normallog**.

**ONLINE_MODE=&lt;yes|no&gt;**

Using online mode,
**fw1-loggrabber** starts output of logging data at the
end of the specified logfile (or fw.log if no logfilename
has been specified). All future log entries will be
displayed. If you use **--logfile** to specify another
logfile to be processed, you have to consider that no data
will be shown, if the file isn&rsquo;t active anymore. This
mode is mainly used for continuously processing FW-1 log
data. If you disable online mode, **fw1-loggrabber**
quits after having displayed the last log entry. This is the
default behaviour and is mainly used for analysis of
historic log data. The correspondent command-line parameters
are **--online** and **--no-online**.

**RESOLVE_MODE=&lt;yes|no&gt;**

With this option, IP addresses
will be resolved to names using FW-1 name resolving
behaviour. This resolving mechanism will not cause the
machine running **fw1-loggrabber** to initiate DNS
requests, but the name resolution will be done directly on
the FW-1 machine. Enabled name resolution is also the
default behaviour of **fw1-loggrabber**. If you disable
resolving mode this will cause IP addresses to be displayed
in log output instead of names. The correspondent
command-line parameters are **--resolve** and
**--no-resolve**.

**RECORD_SEPARATOR=&lt;char&gt;**

This parameter can be used to
change the default record separator (|) into another
character. If you choose a character which is contained in
some log data, the occurrence within the logdata will be
escaped by a backslash.

**LOGGING_CONFIGURATION=&lt;screen|file|syslog&gt;**

The
**LOGGING_CONFIGURATION** parameter can be used for
redirection of logging output to other destinations than the
default destination STDOUT, i.e. screen. Currently
it&rsquo;s possible to redirect output to a file or to
syslog daemon (Unix only). Using the parametes
**OUTPUT_FILE_PREFIX** and **OUTPUT_FILE_ROTATESIZE**,
you can specify more details, if you choose to redirect the
output to a file.

**OUTPUT_FILE_PREFIX=&lt;prefix
of output file&gt;**

This parameter can be used to
define a prefix for the output filename. Eventually the
output file will get the suffix **.log** respectively a
datestamp when it gets rotated. The default value for this
prefix is simply **fw1-loggrabber**. This parameter will
only be used if **LOGGING_CONFIGURATION** is set to
**file**.

**OUTPUT_FILE_ROTATESIZE=&lt;rotatesize
in bytes&gt;**

Using this parameter you can
specify the maximum size of the output files, before they
will be rotated. If the size of the output file exceeds the
given value, the logfile will be rotated to
&lt;OUTPUT_FILE_PREFIX&gt;-YYYY-MM-DD-hhmmss[-x].log. The
default value is 1048576 bytes, which equals 1 megabyte. It
should be obvious that this parameter will only be used if
**LOGGING_CONFIGURATION** is set to **file**.

**SYSLOG_FACILITY=&lt;USER|LOCAL0|...|LOCAL7&gt;**

This parameter can be used to
set the syslog facility to be used (Unix only). Obviously
this is only effective when running **fw1-loggrabber**
with **LOGGING_CONFIGURATION=SYSLOG**.

**FW1_FILTER_RULE=&ldquo;&lt;filterexpression1&gt;[;&lt;filterexpression2&gt;]&rdquo;**

When using this option in the
configuration file, you can define filters for normal
log-mode in the configuration file instead of a commandline
option. You can specify multiple filter rules using multiple
**FW1_FILTER_RULE** lines. All filter rules are related
by OR, i.e. if you specify multiple rules, a log entry will
be displayed if one of the rules matches. Within one filter
rule, you can specify multiple arguments. All of these
arguments are related by AND, i.e. a single filter rule only
matches a given log entry if the log entry is matched by all
arguments. A more detailed description of filter rules you
can find below in a separate chapter about filtering which
also provides various examples.

**AUDIT_FILTER_RULE=&ldquo;&lt;filterexpression1&gt;[;&lt;filterexpression2&gt;]&rdquo;**

In contrast to
**FW1_FILTER_RULE**, **AUDIT_FILTER_RULE** allows
definitions of filters for auditlog-mode within the
configuration file.

## CONFIGURE FW-1
<a name="CONFIGURE FW-1"></a>

For both
authenticated and unauthenticated connections of
**fw1-loggrabber** to FW-1 servers there is the need for
additional configuration on both the FW-1 side and the
**fw1-loggrabber** side. This section describes the
necessary steps to successfully establish a connection.
**

Unauthenticated connections to FW-1 4.1 or NG**

_Configuration of FW-1
server:_

- modify
$FWDIR/conf/fwopsec.conf and define the port to be used for
unauthenticated lea connections (e.g. 50001):

lea_server port 50001 

lea_server auth_port 0

- bounce FW-1
in order to activate changes

[4.1] fwstop ; fwstart 

[NG] cpstop ; cpstart

_Configuration
of FW-1 policy:_

- add a rule to
the policy to allow the port defined above from the
**fw1-loggrabber** machine to the FW-1 management
server.

- install the
policy

_Configuration
of fw1-loggrabber:_

- modify
lea.conf and define the ip address of your FW1 management
station (e.g. 10.1.1.1) and port (e.g. 50001) for
unauthenticated lea connections:

lea_server ip 10.1.1.1 

lea_server port 50001

**Authenticated connections to
FW-1 4.1**

_Configuration of FW-1
server:_

- modify
$FWDIR/conf/fwopsec.conf and define the port to be used for
authenticated lea connections (e.g. 18184):

lea_server port 0 

lea_server auth_port 18184 

lea_server auth_type auth_opsec

- bounce FW-1
in order to activate changes

[4.1] fwstop ; fwstart

- set a
password (e.g. abc123) for the LEA client (e.g.
10.1.1.2)

[4.1] fw putkey -opsec -p
abc123 10.1.1.2

_Configuration
of FW-1 policy:_

- add a rule to
the policy to allow the port defined above from the
**fw1-loggrabber** machine to the FW-1 management
server.

- install the
policy

_Configuration
of fw1-loggrabber:_

- modify
lea.conf and define the ip address of your FW1 management
station (e.g. 10.1.1.1) as well as port (e.g. 18184) and
authentication type for authenticated lea connections:

lea_server ip 10.1.1.1 

lea_server auth_port 18184 

lea_server auth_type auth_opsec

- set password
for the connection to the LEA server. The password has to be
the same as specified on the LEA server.

opsec_putkey -p abc123
10.1.1.1

**Authenticated connections to
FW-1 NG using ssl_opsec**

_Configuration of FW-1
server:_

- modify
$FWDIR/conf/fwopsec.conf and define the port to be used for
authenticated lea connections (e.g. 18184):

lea_server port 0 

lea_server auth_port 18184 

lea_server auth_type ssl_opsec

- bounce FW-1
in order to activate changes

[NG] cpstop ; cpstart

- set a
password (e.g. abc123) for the LEA client (e.g.
10.1.1.2)

[NG] fw putkey -ssl -p abc123
10.1.1.2

_Configuration
of FW-1 policy:_

- create a new
Opsec Application Object with the following details:

- Name: e.g. myleaclient 

- Vendor: User Defined 

- Server Entities: None 

- Client Entities: LEA

- initialize
Secure Internal Communication (SIC) for recently created
Opsec Application Object and enter (and remember) the
activation key (e.g. def456)

- write down
the DN of the recently created Opsec Application Object.
This is your Client Distinguished Name, which you need later
on.

- open the
object of your FW-1 management server and write down the DN
of that object. This is the Server Distinguished Name, which
you will need later on.

- add a rule to
the policy to allow the port defined above as well as port
18210/tcp (FW1_ica_pull) in order to allow pulling of
PKCS#12 certificate from the **fw1-loggrabber** machine
to the FW-1 management server. The port 18210/tcp can be
shut down after the communication between
**fw1-loggrabber** and the FW-1 management server has
been established successfully.

- install the
policy

_Configuration
of fw1-loggrabber:_

- modify
lea.conf and define the ip address of your FW1 management
station (e.g. 10.1.1.1) as well as port (e.g. 18184),
authentication type and SIC names for authenticated lea
connections. The SIC names you can get from the object
properties of your LEA client object respectively the
Management Station object (see above for details about
Client DN and Server DN).

lea_server ip 10.1.1.1 

lea_server auth_port 18184 

lea_server auth_type ssl_opsec 

opsec_sslca_file opsec.p12 

opsec_sic_name &quot;CN=myleaclient,O=cpmodule..gysidy&quot;

lea_server opsec_entity_sic_name
&quot;cn=cp_mgmt,o=cpmodule..gysidy&quot;

- set password
for the connection to the LEA server. The password has to be
the same as specified on the LEA server.

opsec_putkey -ssl -p abc123
10.1.1.1

- get the tool
opsec_pull_cert either from opsec-tools.tar.gz from the
project home page or directly from the OPSEC SDK. This tool
is needed to establish the Secure Internal Communication
(SIC) between **fw1-loggrabber** and the FW-1 management
server.

- get the
clients certificate from the management station (e.g.
10.1.1.1). The activation key has to be the same as
specified before in the firewall policy.

opsec_pull_cert -h 10.1.1.1 -n
myleaclient -p def456

**Authenticated
connections to FW-1 NG using sslca**

_Configuration of FW-1
server:_

- modify
$FWDIR/conf/fwopsec.conf and define the port to be used for
authenticated lea connections (e.g. 18184):

lea_server port 0 

lea_server auth_port 18184 

lea_server auth_type sslca

- bounce FW-1
in order to activate changes

[NG] cpstop ; cpstart

_Configuration
of FW-1 policy:_

- create a new
Opsec Application Object with the following details:

- Name: e.g. myleaclient 

- Vendor: User Defined 

- Server Entities: None 

- Client Entities: LEA

- initialize
Secure Internal Communication (SIC) for recently created
Opsec Application Object and enter (and remember) the
activation key (e.g. def456)

- write down
the DN of the recently created Opsec Application Object.
This is your Client Distinguished Name, which you need later
on.

- open the
object of your FW-1 management server and write down the DN
of that object. This is the Server Distinguished Name, which
you will need later on.

- add a rule to
the policy to allow the port defined above as well as port
18210/tcp (FW1_ica_pull) in order to allow pulling of
PKCS#12 certificate from the **fw1-loggrabber** machine
to the FW-1 management server. The port 18210/tcp can be
shut down after the communication between
**fw1-loggrabber** and the FW-1 management server has
been established successfully.

- install the
policy

_Configuration
of fw1-loggrabber:_

- modify
lea.conf and define the ip address of your FW1 management
station (e.g. 10.1.1.1) as well as port (e.g. 18184),
authentication type and SIC names for authenticated lea
connections. The SIC names you can get from the object
properties of your LEA client object respectively the
Management Station object (see above for details about
Client DN and Server DN).

lea_server ip 10.1.1.1 

lea_server auth_port 18184 

lea_server auth_type sslca 

opsec_sslca_file opsec.p12 

opsec_sic_name &quot;CN=myleaclient,O=cpmodule..gysidy&quot;

lea_server opsec_entity_sic_name
&quot;cn=cp_mgmt,o=cpmodule..gysidy&quot;

- get the tool
opsec_pull_cert either from opsec-tools.tar.gz from the
project home page or directly from the OPSEC SDK. This tool
is needed to establish the Secure Internal Communication
(SIC) between **fw1-loggrabber** and the FW-1 management
server.

- get the
clients certificate from the management station (e.g.
10.1.1.1). The activation key has to be the same as
specified before in the firewall policy. After that copy the
resulting PKCS#12 file (default: opsec.p12) to your
**fw1-loggrabber** directory.

opsec_pull_cert -h 10.1.1.1 -n
myleaclient -p def456

## FILTERING
<a name="FILTERING"></a>

WARNING: if you
are using the filtering functionality starting from v2.0
upwards, beware that it has not been tested extensively yet!
Filter rules provide the possibility to display only log
entries that match a given set of rules. There can be
specified one or more filter rules using one or multiple
**--filter** arguments on the command line. All
individual filter rules are related by OR. That means a log
entry will be displayed if at least one of the filter rules
matches. Within one filter rule, there can be specified
multiple arguments. All these arguments are related by AND.
That means a filter rule matches a given log entry only, if
all of the filter arguments match. **

Supported filter arguments in normal mode**

-
action=&lt;ctl|accept|drop|reject|encrypt|decrypt|keyinst&gt;

- dst=&lt;IP address&gt; 

- endtime=&lt;YYYYMMDDhhmmss&gt; 

- orig=&lt;IP address&gt; 

- product=&lt;VPN-1 &amp; FireWall-1|SmartDefense&gt; 

- proto=&lt;icmp|tcp|udp&gt; 

- rule=&lt;rulenumber|startrule-endrule&gt; 

- service=&lt;portnumber|startport-endport&gt; 

- src=&lt;IP address&gt; 

- starttime=&lt;YYYYMMDDhhmmss&gt;

**Supported filter arguments
in audit mode**

-
action=&lt;ctl|accept|drop|reject|encrypt|decrypt|keyinst&gt;

- administrator=&lt;string&gt; 

- endtime=&lt;YYYYMMDDhhmmss&gt; 

- orig=&lt;IP address&gt; 

- product=&lt;SmartDashboard|Policy Editor|SmartView
Tracker|SmartView Status|SmartView Monitor|System
Monitor|cpstat_monitor|SmartUpdate|CPMI Client&gt; 

- starttime=&lt;YYYYMMDDhhmmss&gt;

**Negation of
arguments**

If you specify &rsquo;!=&rsquo;
instead of &rsquo;=&rsquo; between name and value of the
filter argument, you can negate the name/value pair.

**Specifying multiple argument
values**

You can specify multiple
argument values by separating the values by
&rsquo;,&rsquo;.

**Specifying IP addresses as
argument values**

For arguments that expect IP
addresses, you can specify either a single IP address,
multiple IP addresses separated by &rsquo;,&rsquo; or a
network address with netmask (e.g. 10.0.0.0/255.0.0.0).
Currently it&rsquo;s not possible to specify a network
address and a single IP address within the same filter
argument.

**Specifying multiple filter
arguments**

Each filter rule can exist of
multiple filter arguments which have to be separated by
&rsquo;;&rsquo;.

**Examples**

1) display all dropped
connections 

--filter &quot;action=drop&quot;

2) display all
dropped and rejected connections 

--filter &quot;action=drop,reject&quot; 

--filter &quot;action!=accept&quot;

3) display all
log entries generated by rules 20 to 23 

--filter &quot;rule=20,21,22,23&quot; 

--filter &quot;rule=20-23&quot;

4) display all
log entries generated by rules 20 to 23, 30 or 40 to 42 

--filter &quot;rule=20-23,30,40-42&quot;

5) display all
log entries to 10.1.1.1 and 10.1.1.2 

--filter &quot;dst=10.1.1.1,10.1.1.2&quot;

6) display all
log entries from 192.168.1.0/255.255.255.0 

--filter &quot;src=192.168.1.0/255.255.255.0&quot;

7) display all
log entries starting from 2004/03/02 14:00:00 

--filter &quot;starttime=20040302140000&quot;

## FILES
<a name="FILES"></a>

_fw1-loggrabber.conf_

FW1-Loggrabber configuration
file

_lea.conf_

LEA configuration file

## AUTHORS
<a name="AUTHORS"></a>

Torsten
Fellhauer &lt;torsten at fellhauer dash web dot net&gt;
Andrea De Pasquale &lt;a dot depasquale at certego dot
net&gt;

## BUGS
<a name="BUGS"></a>

Please report
bugs using the bug report functionality on

_https://github.com/certego/fw1-loggrabber/issues_

## COPYRIGHT
<a name="COPYRIGHT"></a>

Copyright (c)
2003-2005 Torsten Fellhauer, Xiaodong Lin

Copyright (c)
2014 CERTEGO s.r.l.

Redistribution
and use in source and binary forms, with or without
modification, are permitted provided that the following
conditions are met:

1.
Redistributions of source code must retain the 

above copyright notice, this list of conditions 

and the following disclaimer.

2.
Redistributions in binary form must reproduce 

the above copyright notice, this list of con- 

ditions and the following disclaimer in the 

documentation and/or other materials provided 

with the distribution.

THIS SOFTWARE
IS PROVIDED BY THE AUTHOR AND CONTRIBUTORS &lsquo;&lsquo;AS
IS&rsquo;&rsquo; AND ANY EXPRESS OR IMPLIED WARRANTIES,
INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE AUTHOR OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR
OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH
DAMAGE.

## CREDITS
<a name="CREDITS"></a>

Stefan Siebert
for making the start of this project possible. Xiaodong Lin
with his excellent Opsec skills for helping me in further
development of **fw1-loggrabber**.

* * *