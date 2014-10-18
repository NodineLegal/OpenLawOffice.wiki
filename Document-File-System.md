## Base file directory
* Matters
  * {Matter Title} ({Case Number})
* Clients
  * {Last}, {First} {Middle}
    * {Matter Title} ({Case Number}) - Shortcut linked to Matters/*
  * {Company}
    * {Matter Title} ({Case Number}) - Shortcut linked to Matters/*
* Jurisdictions
  * {Jurisdiction}
    * {Matter Title} ({Case Number}) - Shortcut linked to Matters/*

## Issues
* Tracking or notification of changes on the filesystem to system
  * Prevent changes - Not a feasible solution
  * Monitor changes
    * Poll - build every ___ often, or on some other event.
    * Real-time - needs to be done using a service.  The .net framework has the [FileSystemWatcher Class](http://msdn.microsoft.com/en-us/library/system.io.filesystemwatcher(v=vs.110).aspx).  Care must be taken to not solely rely on the FileSystemWatcher as there are situations in which it fires multiple events or in which it may fail to fire events.  



http://www.codeproject.com/Articles/146757/Add-Remove-Startup-Folder-Shortcut-to-Your-App