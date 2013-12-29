Development is broken into milestones
Complete indicates working in our development environment.  Please note, we do not intend complete to mean tested or that it is even in its final form.  Please report issues.

0.1 
* ReST Interface - complete
* Facility - complete
 * Logging - complete
 * Error handling - complete
 * Communications - complete
* Security - complete
 * Areas - complete
     * Create - complete
     * Edit - complete
     * Disable - complete
     * Manage related ACLs - complete
 * ACLs - complete
     * Create - complete
     * Edit - complete
     * Users - complete
     * Create - complete
     * Edit - complete
     * Disable - complete
     * Manage related ACLs - complete
 * Authentication - complete
 * Authorization - complete
* Matters
 * Create - complete
 * Edit - complete
 * Categorized tagging - complete
 * Manage related users - complete
 * Manage access rights - secured resource
* Web Interface


0.2 - CRM
* Server Aspects
 * Business Contact
     * Create
     * Update
     * List
     * Get
     * Disable
     * Delete
 * Individual Contact
     * Create
     * Update
     * List
     * Get
     * Disable
     * Delete 
* Client
 * Business Contacts
     * Create
     * Edit
     * Manage tagging
     * Disable
     * Manage related Matters
 * Individual Contacts
     * Create
     * Edit
     * Manage tagging
     * Disable
     * Manage related Matters
 * Matters
     * Manage related BusinessContacts
     * Manage related IndividualContacts


0.3 - Tasking
* Server Aspects
 * Task
     * Create
     * Update
     * Get
     * List
     * Disable
     * Delete
* Client
 * Task
     * Create
     * Edit
     * Disable
     * Manage related Matters
     * Manage related BusinessContacts
     * Manage related IndividualContacts
     * Manage Time Tracking
        * Create
        * Modify
        * Get
        * List
        * Filter List
        * Disable
     * Subtasking
     * Delegation of tasks
     * Repetition
     * Sequential Dependence
     * Group Dependence
 * CRM
     * BusinessContact
        * Manage related Tasks
     * IndividualContact
        * Manage related Tasks
     * Matters
        * Manage related Tasks


0.4 - Notes
* Server Aspects
 * Create Note
 * Update Note
 * List
 * Get
 * Delete
 * Disable
* Client
 * Business Contacts
     * Manage related Notes
 * Individual Contacts
     * Manage related Notes
 * Matters
     * Manage related Notes
 * Tasks
     * Manage related Notes
 * Related Notes Management View - this is a view usable in any situation above
     * Create Note
     * Edit Note
     * Disable Note
     * List Notes
     * Filter Listed Notes
     * Management of tagging


0.5 - Documents
* Server Aspects
 * Attach Document (create new version)
 * Update Document (modify existing version)
 * List
 * Get
 * Delete
 * Disable
* Client
 * Matters
     * Manage related Documents
 * Business Contacts
     * Manage related Documents
 * Individual Contacts
     * Manage related Documents
 * Tasks
     * Manage related Documents
 * Notes
     * Manage related Documents
 * Related Document Management View - this is a view usable in any situation above
     * Attach Document (create new document)
     * Create new version
     * Update existing version
     * Disable Document
     * Management of tagging
     * List Notes
     * Filter Listed Notes
     * Management of Notes - a document may also have notes (confusing as notes may have documents as well)


0.6 - Billing
