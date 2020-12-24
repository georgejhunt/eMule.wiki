## The Cambridge University eMule project Includes:
* eMule-webservice -- A collection of software which runs on an offline server (perhaps on an IIAB)
    * A nodejs express program which interacts with the Android eMule application .
    * An off the shelf email storage and forwarding utility called dovecote which manages users (interfaces with sqlite of mysql)
    * An email routing and transfer agent (MTA) called exim4.
    * A javascript email client -- called roundcube.
* eMule-admin -- A keystone.js application which runs in the cloud, to provide a list of email targets, for the eMule android appication.
* eMule - an android application -- which interacts with offline schools to synchronice email messages from its internal storage and targeted offline machines. When eMule has cellular connectivity, it synchronizes email from its storage bi-directionally to world wide targets by way of a google email account.

There is an introductory description of putting exim4, dovecot, and roundcube together to create an offline email system at http://t-machine.org/index.php/2014/06/27/webmail-on-your-debian-server-exim4-dovecot-roundcube/



