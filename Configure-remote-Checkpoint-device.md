For both authenticated and unauthenticated connections of FW1-LogGrabber to Checkpoint devices there is the need for additional configuration on both the server and the client side. This section describes the necessary steps to successfully establish a connection with one of the followind methods.

* [Authenticated connections using sslca](#authenticated-connections-using-sslca)
* [Authenticated connections using ssl_opsec](#authenticated-connections-using-ssl_opsec)
* [Authenticated connections](#authenticated-connections) (not recommended)
* [Anauthenticated connections](#unauthenticated-connections) (not recommended)

# Unauthenticated connections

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

# Authenticated connections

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

# Authenticated connections using ssl_opsec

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

# Authenticated connections using sslca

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