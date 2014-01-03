# Design of Disabling a Matter

## Background
We do not delete objects from the data store, we simply disable them.  Disabling serves to make the object unavailable to users.  They will remain available to tools capable of accessing the data store.  This allows for system administrators, that actually know what they are doing, to delete the object(s) while preserving audit controls on disabled objects.

## Concerns
1. The system is designed around matters, what happens to a matter should trickle down (cascade).
2. Permissions - how to properly consider the user's permissions in the disable cascade.
3. Notice - this is serious business, users need to know and prove they know what they are doing before it is done.

## Discussion of Implementation
About the only time I can ever imagine a matter being disabled is in the event that a user creates a duplicate matter.  Even then, this is a very touchy situation as it can have unexpected consequences as all relations will need disabled.  Then you must consider the zombie objects left hanging without relation, do they get disabled or do they remain zombies? The best solution is going to be to force disable of relationship mapping between the matter and the related object (e.g., matter_tag) then if it is an object that has a unique instance to the matter (again matter_tag would be) then it gets disabled with user notice, but without user approval.  Then, we must consider the objects with multiple relations to matters such as documents or contacts.  These will need presented to the user, giving the user the ability to disable them, if and only if, there is not currently existing a relationship to another, non-disabled matter.  The next consideration is authority or permission to disable.  We are dealing with areas and secured objects.  These permissions need checked and the user should be required to have such permission on every object that is mandatory or optional and should be notified before the disable even attempts to run.  Disable should not even be possible if the user does not have permission on a mandatory object.  User should receive additional warning on objects that are optional for which they do not have the required permission.

## Implementation
### Delete Get Verb
1. Check matter
2. Check matter_tag for all related tags
3. Check responsible_user for all related users (never disable user)
4. Check matter_business_contact for all ... (optional disable)
5. Check matter_individual_contact for all ... (optional disable)
6. Check matter_task for all ...
7. Check task_time for all related tasks
8. Check matter_note for all related notes
9. Check matter_document for all ... (optional disable)
10. Check secured_resource_acl permissions (should match matter permissions)
Anything not marked as "optional disable" must result in a notice to the user stating they do not have the required permission to disable and explain the problem.  Anything marked as "optional disable" must check the permission relation object ("matter_document") and the object related by the permission ("document").  If the permission relation object fails, then it must fail as if it was not marked as "optional disable".  If the object related by the permission fails then it must not present the user with a disable option and must explain the problem.

Assuming no prevention was encountered, the user is then presented with an interface stating that the matter will be disabled and given checkboxes for objects that are optional and for which the user has the required permission.

### Delete Post Verb
1. Open a transaction
2. Check matter_document
3. Disable each matter_document
4. Check each document if requested
5. Disable each document if requested
6. Check each matter_note
7. Disable each matter_note
8. Check each matter_task
9. Disable each matter_task
10. Check each task_time for each task in matter_task
11. Disable each task_time for each task in matter_task
12. Check each matter_individual_contact
13. Disable each matter_individual_contact
14. Check each individual_contact if requested
15. Disable each individual_contact if requested
16. Check each matter_business_contact
17. Disable each matter_business_contact
18. Check each business_contact if requested
19. Disable each business_contact if requested
20. Check each responsible_user
21. Disable each responsible_user
22. Check each matter_tag
23. Disable each matter_tag
24. Disable matter
25. Commit transaction (if no error, otherwise rollback - its all or nothing)