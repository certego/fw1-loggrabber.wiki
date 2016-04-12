## INSTALLATION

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

