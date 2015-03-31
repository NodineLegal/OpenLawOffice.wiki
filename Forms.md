Feature: storing of common form field data in OLO to be pushed, on request, to external apps for their use.

Example: Most attorneys have a standard set of forms which they use to enter a case.  Consider, for this example, an entry of appearance.  There are certain words and phrases that change, based on the client.  Specifically, the jurisdictional language about which court, the case caption, case number, client gender and others.  

Analysis: Attorney documents are frequently generic, but often customized to meet the specific requirements of each attorney/firm.  Therefore, each attorney and/or firm should prepare their own forms.  This allows each to use their own software, one layouts and other customization.  It There is no way to accurately predict every possible field the attorney may want.  For instance, one attorney may refer to gender in the same form in which another attorney does not.  Neither is right or wrong.

Implementation: Fields are specific to a matter, but not specific to a form.  Users can define and update field names and values.  Names are globally applied, values are applied per matter.  For example, user adds a new field called "Case Number" then all matters will now have that field.  This reduces the amount of maintenance necessary on a per matter basis.  Just because there is a field, does not mean the field must have a value (nullable).

Use Cases:
Create field: User clicks the plus icon to add a form found on the left hand menu.  Page loads prompting user for the field name and description of field.  User supplies a name and, optionally a description and the system updates the database to make that name now available in all forms.
Delete field: disables field, never deletes.  User click on forms found on left hand menu.  Pages loads showing all form field names.  User clicks the "X" icon and is prompted to confirm disabling the field and told it will prevent any forms from properly working that use that field.
Edit: ...
List fields: see delete.

As form values are on a per matter basis, then individual values may be accessed from within the matter.  


Data structure:
form_field: 
   id serial
   title text
form_field_matter:
   matter_id uuid
   form_field_id int
   value text