The current design establishes "Areas" or "Security Areas" and "Secured Resources".

Areas are our way of attempting to clearly delineate usage boundaries within the system.  We did this first by class, but that is entirely to bulky for the target small firm audience.  In a large firm it makes more sense to give a paralegal access to areas a secretary would not and so on.  However, in most small firms the secretary does many of the same job tasks as a paralegal just without the degree and certification(s).  So while areas are useful (perhaps your secretary should not be able to enter billable time or make adjustments to invoices) we really needed a way to control access on a per resource level.
Enter secured resources.  Secured resources were designed to be a globally unique identifier for a resource that needed fine grain access.  For instance, a matter may be accessible to one paralegal but not another.  Again, in a small firm, probably not necessary, but as the firm grows this would be a way to limit accessibility to confidential information.

The drawback becomes managing resource access, more specifically initial permissions.  We do not want a user to be required to enter permissions for every secured resource unless they choose.  The most effective solution becomes apparent, inheritance from the most basic or lowest level secured resource to its higher level resources.  For instance, set permissions for user Bob on a matter and any task, document, time entries or other system object of that matter should follow the permission of the matter unless overridden on the higher level object.

The next question, is what about a system object that is not considered a secured resource?  They should all inherit the permissions of the lower level object.  For instance the matter_contact (Database table name) should inherit the permissions of the matter.
Finally (for now), we must address the case of a secured resource allowing access that is prohibited on the lower level object.  For example, user Bob has access right to modify a matter_contact but does not have modify access rights to the matter.  In this case, the system should refuse to make the modification.

System Object Checks (using db table names):

contact - area
document - area, matter sr (if entry in document_matter), task sr (if entry in document_task), document sr
document_matter - area(matter), matter sr, document sr
matter - Area & SR
