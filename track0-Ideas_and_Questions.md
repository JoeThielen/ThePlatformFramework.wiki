This page lists ideas for *track0* future exploration as well as questions which may need consideration.

## Ideas
###  Multiple network adapters?  
* To completely separate *TPF* fraffic from other Qubes system traffic.  
* Could also allow for a separate method for system administration...


## Questions
* What to do about the CentOS HVM boot and CPU lockup issues?  
  * **UPDATE 9/23/2016:** This may be resolved now.
  * [GitHub thread](https://github.com/QubesOS/qubes-issues/issues/1943)
* Qubes/HVM management - remotely?
  * TPF HVMs are set to automatically boot.  They are also set to automatically restart in the event they are shutdown (via cron in *dom0*).
  * But what about remote management?  What if an HVM is locked up and needs to be manually rebooted?
    * For that matter, what about Qubes itself?  What if the entire machine locks up?
    * Qubes specifically has no networking in *dom0*, for good reason.  But *dom0* is the only place where HVMs can be manipulated.  
      * Need some kind of management system to deal with this!


