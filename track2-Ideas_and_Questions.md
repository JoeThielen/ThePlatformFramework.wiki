This page lists ideas for *track2* future exploration as well as questions which may need consideration.

## Ideas
* Employ *Single Packet Authorization (SPA)* on *tpf-admin* to enable *port knocking*-type functionality to hide admin SSH facility.
* Employ *Nagios* on *tpf-admin* for monitoring of TPF VMs and for alerting.
* Create backup method on *tpf-admin* for backing up TPF- and app-related information.

## Questions
* Qubes/HVM management - remotely?
  * TPF HVMs are set to automatically boot.  They are also set to automatically restart in the event they are shutdown (via cron in *dom0*).
  * But what about remote management?  What if an HVM is locked up and needs to be manually rebooted?
    * For that matter, what about Qubes itself?  What if the entire machine locks up?
    * Qubes specifically has no networking in *dom0*, for good reason.  But *dom0* is the only place where HVMs can be manipulated.  
      * Need some kind of management system to deal with this!
      * **Create program to be run in *dom0* which polls *tpf-admin* location for certain commands to trigger certain admin events in *dom0* ???**
* Neo4j connection encryption (HTTPS).




