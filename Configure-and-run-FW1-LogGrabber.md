# Configuration files

## lea.conf file

Starting with version 1.11, FW1-LogGrabber uses the default connection configuration procedure for OPSEC applications. This includes server, port and authentication settings. From now on, all this parameters can only be configured using the configuration file `lea.conf` (see `--leaconfigfile` option to use a different LEA configuration file) and not using the command-line as before.

* `lea_server ip <IP address>` specifies the IP address of the FW1 management station, to which FW1-LogGrabber should connect to.
* `lea_server port <port number>` is the port on the FW1 management station to which FW1-LogGrabber should connect to (for unauthenticated connections only).
* `lea_server auth_port <port number>` is the port to be used for authenticated connection to your FW1 management station.
* `lea_server auth_type <authentication mechanism>` you can use this parameter to specify the authentication
mechanism to be used (default is `sslca`); valid values are `sslca`, `sslca_clear`, `sslca_comp`, `sslca_rc4`, `sslca_rc4_comp`, `asym_sslca`, `asym_sslca_comp`, `asym_sslca_rc4`, `asym_sslca_rc4_comp`, `ssl`, `ssl_opsec`,
`ssl_clear`, `ssl_clear_opsec`, `fwn1` and `auth_opsec`.
* `opsec_sslca_file <p12-file>` specify the location of the PKCS#12 certificate, when using authenticated connections.
* `opsec_sic_name <LEA client SIC name>` is the SIC name of the LEA client for authenticated connections.
* `lea_server opsec_entity_sic_name <LEA server SIC name>` is the SIC name of your FW1 management station when using authenticated connections.

## fw1-loggrabber.conf file

This paragraph deals with the options that can be set within the configuration file. The default configuration file is `fw1-loggrabber.conf` (see `--configfile` option to use a different configuration file). The precedence of given options is as follows: command line, configuration file, default value. E.g. if you set the resolve-mode to be used in the configuration file, this can be overwritten by command line option `--noresolve`; only if an option isn't set neither on command line nor in the configuration file, the default value will be used.

* `DEBUG_LEVEL=<0-3>` sets the debug level to the specified value; zero means no output of debug information, and further levels will cause output of program specific as well as OPSEC specific debug informations.
* `FW1_LOGFILE=<name of log file>` specifies the name of the FW1 logfile to be read; this can be either done exactly or using only a part of the filename; if no exact match can be found in the list of logfiles returned by the FW-1 management station, all logfiles which contain the specified string are processed; if this
parameter is omitted, the default logfile `fw.log` will be processed.
* `FW1_OUTPUT=<files|logs>` specifies whether FW1-LogGrabber should only display the available logfiles (`files`) on the FW11 server or display the content of these logfiles (`logs`).
* `FW1_TYPE=<ng|2000>` choose which version of FW1 to connect to; for Checkpoint FW-1 5.0 you have to specify `NG` and for Checkpoint FW-1 4.1 you have to specify `2000`.
* `FW1_MODE=<audit|normal>` specifies whether to display `audit` logs, which contain administrative actions, or `normal` security logs, which contain data about dropped and accepted connections.
* `ONLINE_MODE=<yes|no>` when using online mode, FW1-LogGrabber starts retrieving logging data from the
end of the specified logfile and displays all future log entries; this mode is mainly used for continuously processing FW1 log data; if you disable online mode, FW1-LogGrabber quits after having displayed the last log entry.
* `RESOLVE_MODE=<yes|no>` with this option (enabled by default), IP addresses will be resolved to names using FW1 name resolving behaviour; this resolving mechanism will not cause the machine running FW1-LogGrabber to initiate DNS requests, but the name resolution will be done directly on the FW1 machine; if you disable resolving mode, IP addresses will be displayed in log output instead of names.
* `RECORD_SEPARATOR=<char>` can be used to change the default record separator `|` (pipe) into another
character; if you choose a character which is contained in some log data, the occurrence within the logdata will be escaped by a backslash.
* `LOGGING_CONFIGURATION=<screen|file|syslog>` can be used for redirecting logging output to other destinations than the default destination `STDOUT`; currently it is possible to redirect output to a file or to the syslog daemon.
* `OUTPUT_FILE_PREFIX=<prefix of output file>` when using file output, this parameter defines a prefix for the output filename; default value is simply `fw1-loggrabber`.
* `OUTPUT_FILE_ROTATESIZE=<rotatesize in bytes>` when using file output, this parameter specifies the maximum size of the output files, before they will be rotated with suffix `-YYYY-MM-DD-hhmmss[-x].log`; default value is 1048576 bytes, which equals 1 MB; setting a zero value disables file rotation.
* `SYSLOG_FACILITY=<USER|LOCAL0|...|LOCAL7>` when using syslog output, this parameter sets the syslog facility to be used.
* `FW1_FILTER_RULE="<filterexpression1>[;<filterexpression2>]"` defines filters for `normal` log mode; you can find a more detailed description of filter rules, along with some examples, [in a separate chapter below](#filtering).
* `AUDIT_FILTER_RULE="<filterexpression1>[;<filterexpression2>]"` defines filters for `audit` log mode; you can find a more detailed description of filter rules, along with some examples, [in a separate chapter below](#filtering).

# Command line options

In the following lines, all available command line options are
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


## Filtering

Filter rules provide the possibility to display only log entries that match a given set of rules. There can be
specified one or more filter rules using one or multiple `--filter` arguments on the command line.

All individual filter rules are related by OR. That means a log entry will be displayed if at least one of the filter rules matches. You can specify multiple argument values by separating the values by `,` (comma).

Within one filter rule, there can be specified multiple arguments which have to be separated by `;` (semi-colon). All these arguments are related by AND. That means a filter rule matches a given log entry only, if all of the filter arguments match.

If you specify `!=` instead of `=` between name and value of the filter argument, you can negate the name/value pair.

For arguments that expect IP addresses, you can specify either a single IP address, multiple IP addresses separated by `,` (comma) or a network address with netmask (e.g. `10.0.0.0/255.0.0.0`). Currently it is not possible to specify a network address and a single IP address within the same filter argument.

### Supported filter arguments

Normal mode:
```
action=<ctl|accept|drop|reject|encrypt|decrypt|keyinst>
dst=<IP address>
endtime=<YYYYMMDDhhmmss>
orig=<IP address>
product=<VPN-1 & FireWall-1|SmartDefense>
proto=<icmp|tcp|udp>
rule=<rulenumber|startrule-endrule>
service=<portnumber|startport-endport>
src=<IP address>
starttime=<YYYYMMDDhhmmss>
```

Audit mode:
```
action=<ctl|accept|drop|reject|encrypt|decrypt|keyinst>
administrator=<string>
endtime=<YYYYMMDDhhmmss>
orig=<IP address>
product=<SmartDashboard|Policy Editor|SmartView Tracker|SmartView Status|SmartView Monitor|System Monitor|cpstat_monitor|SmartUpdate|CPMI Client>
starttime=<YYYYMMDDhhmmss>
```

### Example filters

Display all dropped connections:
```
--filter "action=drop"
```

Display all dropped and rejected connections:
```
--filter "action=drop,reject"
--filter "action!=accept"
```

Display all log entries generated by rules 20 to 23:
```
--filter "rule=20,21,22,23"
--filter "rule=20-23"
```

Display all log entries generated by rules 20 to 23, 30 or 40 to 42:
```
--filter "rule=20-23,30,40-42"
```

Display all log entries to `10.1.1.1` and `10.1.1.2`:
```
--filter "dst=10.1.1.1,10.1.1.2"
```

Display all log entries from `192.168.1.0/255.255.255.0`:
```
--filter "src=192.168.1.0/255.255.255.0"
```

Display all log entries starting from `2004/03/02 14:00:00`:
```
--filter "starttime=20040302140000"
```