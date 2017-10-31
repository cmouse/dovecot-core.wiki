Welcome to the Dovecot Wiki
===========================

-   Back to **[Dovecot homepage](http://www.dovecot.org/)**

-   [QuickConfiguration](QuickConfiguration#) for people in hurry

-   [Why doesn't Dovecot work?](WhyDoesItNotWork#)

Dovecot Wiki Contents
=====================

Generic information about mail servers
======================================

-   [Overview of how everything works together](MailServerOverview#)

-   Mail protocols: [IMAP](http://en.wikipedia.org/wiki/Imap), [POP3](http://en.wikipedia.org/wiki/Pop3) and [SMTP](http://en.wikipedia.org/wiki/Smtp)

-   [Mail delivery agents and Sieve](MDA#)

-   [Mailbox formats](MailboxFormat#)

    -   [Dovecot's index files](IndexFiles#)

-   [User authentication](Authentication#)

    -   [SASL](Sasl#)

Dovecot installation
====================

It's a good idea to start with a simple Dovecot installation to see that everything works. After that you can start changing things one at a time, so if you run into trouble you know immediately where the problem is.

If you're in a hurry and you already know enough about mail servers, [QuickConfiguration](QuickConfiguration#) may be more helpful to you instead.

1.  Installing

    -   [Compiling from sources](CompilingSource#)

    -   [Installing prebuilt binaries](PrebuiltBinaries#)

2.  [Checking where mail is delivered to](FindMailLocation#)

3.  [Configuring Dovecot](BasicConfiguration#)

4.  [Running Dovecot](RunningDovecot#)

5.  [Logging](Logging#)

6.  [Testing that everything works](TestInstallation#)

    -   [Testing POP3 installation](TestPop3Installation#)

7.  [Finishing the test installation](FinishBasicConfiguration#)

Dovecot configuration
=====================

-   [Configuration file syntax](ConfigFile#)

-   Starting guidelines

    -   [System users](SystemUsers#)

    -   [Virtual users](VirtualUsers#)

    -   [System users used by Dovecot](UserIds#)

-   [Authentication configuration](Authentication#)

    -   [Password databases](PasswordDatabase#)

    -   [User databases](UserDatabase#)

    -   [Multiple authentication databases](Authentication/MultipleDatabases#)

    -   [Kerberos](Authentication/Kerberos#)

    -   [Restricting users' access](Authentication/RestrictAccess#)

    -   [Special authentication features](PasswordDatabase/ExtraFields#)

        -   [IMAP/POP3/LMTP Proxying](PasswordDatabase/ExtraFields/Proxy#)

    -   [Master users](Authentication/MasterUsers#)

    -   [Caching](Authentication/Caching#)

-   [Mailbox location configuration](MailLocation#)

    -   [Mails stored in local disk](MailLocation/LocalDisk#)

    -   [Mails stored in shared filesystem](MailLocation/SharedDisk#) ([NFS](NFS#), clustered FS).

        -   [Director](Director#) for easily proxying same user to same server to avoid caching problems.

    -   [Maildir configuration](MailLocation/Maildir#)

    -   [Mbox configuration](MailLocation/Mbox#)

    -   [Namespaces](Namespaces#)

    -   [Shared mailboxes](SharedMailboxes#)

-   [Mailbox settings](MailboxSettings#)

-   [Service settings](Services#)

    -   [Login processes and their settings](LoginProcess#)

-   [SSL](SSL#) settings and certificate creation

-   [Plugins](Plugins#)

    -   [Quota](Quota#)

    -   [Access Control Lists](ACL#) (ACLs)

-   [Dovecot as a IMAP server](IMAPServer#)

-   [Dovecot as a POP3 server](POP3Server#)

-   [LDA](LDA#) (Local Delivery Agent) and [LMTP](LMTP#)

-   [Sieve](Pigeonhole/Sieve#) and [ManageSieve](Pigeonhole/ManageSieve#)

-   [Post-login scripting](PostLoginScripting#)

-   [Replication](Replication#) with dsync

HOWTOs, examples and tutorials
==============================

-   [HOWTOs, examples and tutorials](HowTo#) for different installations

-   [Existing Dovecot installations](DovecotServerInstallations#)

Migration from existing systems
===============================

-   [From other IMAP/POP3 servers](Migration#)

    -   [My mailboxes are lost after migrating to Dovecot!](MissingMailboxes#)

-   [Upgrading Dovecot to a new version](Upgrading#)

-   [Converting between mailbox formats](Migration/MailFormat#) (mbox \<-\> Maildir, etc.)

Troubleshooting
===============

-   [Why doesn't Dovecot work?](WhyDoesItNotWork#)

-   [Finding the error message from logs](Logging#)

-   [Debugging authentication](Debugging/Authentication#)

-   [Process tracing](Debugging/ProcessTracing#) is useful when Dovecot seems slow or hangs completely

-   [Rawlog](Debugging/Rawlog#) can be used to log post-login IMAP/POP3 traffic

-   [mbox errors and crashes](MboxProblems#)

-   [Client issues and configuration](Clients#)

    -   [Negative UIDs / message sets](Clients/NegativeUIDs#)

    -   [Debugging using Thunderbird's logging](Debugging/Thunderbird#)

-   [Time moved backwards](TimeMovedBackwards#) error

-   [%d expands to empty string](DomainLost#)

-   [pre-authenticated sessions](PreAuth#)

-   [Sending bug reports](http://dovecot.org/bugreport.html), debugging crashes and sniffing network traffic

Tuning
======

-   [Performance tuning](PerformanceTuning#)

-   [Security tuning](SecurityTuning#)

    -   [Chrooting](Chrooting#)

Reference
=========

-   [Dovecot's design](Design#)

-   [Client issues and configuration](Clients#)

-   [Timeout handling](Timeouts#)

Misc
====

-   [Dovecot Tools and Utilities](Tools#)

-   [Current features and roadmap](CoreFeatures#) / [another features page](DovecotFeatures#) (These need to be merged somehow)

-   [Testimonials](Testimonials#)

-   [OrphanedPages](OrphanedPages#) (that are not linked to by other pages)
